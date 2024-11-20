## stderr가 빈 문자열로 나오는 이유 파악
- 없는 명령어(docker lsls)를 친 경우 exec이 빈 문자열을 반환한다
	- stderr가 연결이 되지 않아서 `docker: 'lsls' is not a docker command. See 'docker --help` 에러 문구가 나오지 않는 것으로 파악

```js
export async function requestDockerCommand(
    httpService: HttpService,
    containerId: string,
    command: Array<string>
) {
    const exec = await httpService.axiosRef.post(
        `${process.env.SANDBOX_URL}/containers/${containerId}/exec`,
        {
            AttachStdin: false,
            AttachStdout: true,
            AttachStderr: true,
            Tty: false,
            Cmd: command,
        }
    );
    const response = await httpService.axiosRef.post(
        `${process.env.SANDBOX_URL}/exec/${exec.data.Id}/start`,
        {
            Detach: false,
            Tty: true,
            ConsoleSize: [80, 64],
        }
    );

    return response.data;
}
```
- 여기서 `AttachStderr: true`이고 그 밑의 `tty`가 `false`여서 `stderr` 문구가 나오지 않았음
### tty 둘 다 false로 두는 경우
![둘다_false_인경우](https://github.com/user-attachments/assets/217b4216-2a3f-4138-8f23-e7ad4704c145)
- application/vnd.docker.multiplexed-stream 형태로 전송됨
### tty 둘 다 true로 두는 경우
![둘다_true인경우](https://github.com/user-attachments/assets/58d010db-cf87-4057-95c5-839a25488e44)
- 이런식으로 터미널 제어문자가 생기는 것을 볼 수 있다

## tty 옵션이 정확히 뭐지?
- tty에 따라서 출력이 달라진다
- 달라진 출력에 따라 parsing을 해야하므로 tty 옵션에 대해 정확히 알 필요성이 생겼다
- docker api 공식문서에 따르면
### tty false

>When the TTY setting is disabled in [`POST /containers/create`](https://docs.docker.com/reference/api/engine/version/v1.45/#operation/ContainerCreate), the HTTP Content-Type header is set to application/vnd.docker.multiplexed-stream and the stream over the hijacked connected is multiplexed to separate out `stdout` and `stderr`. The stream consists of a series of frames, each containing a header and a payload.

- tty가 비활성화 되어 있으면 Content-Type이 `application/vnd.docker.multiplexed-stream`으로 설정
- stdout과 stderr가 별도의 스트림으로 분리되고
- 데이터가 프레임 단위로 전송된다
	- 프레임 구조
	- \[Header 8bytes\]\[Payload N bytes\]
		- 첫 byte: 스트림 타입 (0: stdin, 1: stdout, 2: stderr)
		- 2-4 bytes: 예약된 공간 (0으로 채워짐)
		- 5-8 bytes: 페이로드 크기 (uint32, big endian)

- `     :docker: 'ls' is not a docker command..`를 바이트로 분석하면
- 02 20 20 20 20 20 20 3a 64 6f 63 6b 65 72 3a 20 27 6c 73 27 20 69 73 20 6e 6f 74 20 61 20 64 6f 63 6b 65 72 20 63 6f 6d 6d 61 6e 64 2e 0a
- 여기서 맨 앞의 바이트는 2로 stderr를 나타내고 3a까지 프레임 그 뒤는 페이로드이다
	- 다만 0으로 채워지는게 아닌 공백으로 채워지는데 이것은 rawdata를 확인한게 아닌 response.data를 확인해서 그런것 같다.

- `      Using default tag: latest` 를 바이트로 분석하면
- 01 20 20 20 20 20 20 1a 55 73 69 6e 67 20 64 65 66 61 75 6c 74 20 74 61 67 3a 20 6c 61 74 65 73 74
- 맨 앞의 바이트는 1로 stdout를 나타낸다 1a까지는 프레임 그 뒤는 페이로드이다.
### tty true

> When the TTY setting is enabled in `POST /containers/create`, the stream is not multiplexed. The data exchanged over the hijacked connection is simply the raw data from the process PTY and client's `stdin`.

- tty가 true인 경우 프로세스 PTY와 클라이언트의 stdin으로부터 오는 원시 데이터이다
```
c1ec31eb5944: Pulling fs layer 
[1B[1A[2K
c1ec31eb5944: Downloading     719B/2.459kB
[1B[1A[2K
c1ec31eb5944: Downloading  2.459kB/2.459kB
[1B[1A[2K
c1ec31eb5944: Download complete 
```
- 위의 `[1B[1A[2K`의 의미
- 터미널의 커서 제어 시퀀스
	- GUN 홈페이지에 따르면(https://www.gnu.org/software/screen/manual/html_node/Control-Sequences.html)
- `ESC [ Pn A` : Cursor Up
- `ESC [ Pn B`:  Cursor Down
- `ESC [ Pn K`: Erase in Line (Pn이 2이면 전체 라인)
- 커서를 up하고 전체라인을 지우는 제어 시퀀스 코드이다
- 즉 위의 코드는
- Downloading을 잘 보여주기 위해 Downloading     719B/2.459kB를 지우고 Downloading  2.459kB/2.459kB를 보여주고 Downloading  2.459kB/2.459kB를 지우고 Download complete를 보여주는 코드이다
![제어문자_예시](https://github.com/user-attachments/assets/87d224a8-520e-45a0-867a-b80afb12786e)
- pulling fs layer -> Downloading  2.459kB/2.459kB -> Download complete로 바뀌는 것을 보면 된다
- 사진으로 나타내면
![제어문자_1단계](https://github.com/user-attachments/assets/a8c985cf-61b8-41ea-aab4-16b15ac6eb9c)
![제어문자_2단계](https://github.com/user-attachments/assets/460d2f04-f31b-4108-923f-0ad145bc9e05)
![제어문자_3단계](https://github.com/user-attachments/assets/3792311a-0de6-4468-a017-6aeb20f9efd5)


