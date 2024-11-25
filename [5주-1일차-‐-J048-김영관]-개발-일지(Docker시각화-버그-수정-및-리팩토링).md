# 체크 포인트

- docker pull image 후 docker run image하면 애니메이션 동작이 안됨문제
- image와 container의 색상이 맞지 않는 문제

# Docker image, Container색상 맞추기

## 문제 내역

- `docker run` , `docker create` 시 같은 이미지에 대한 Image, Container에 색상이 모두 다르게 입혀지는 문제가 발생했다.

## 문제 원인

문제가 되는 상황이 발생한다.

과정)

1. `docker pull hello-world` 로 hello-world이미지를 다운받는다.
2. `docker pull alpine` 명령으로 alpine이미지를 다운받는다.
3. docker ps로 확인하면, 서버로부터 받은 이미지의 순서는 변경된다.
4. 원래는 hello-world가 index=0 이었지만, 위의 과정을 거치면 index=0 → alpine, index=1 → hello-world가 된다.

→ 이미지 순서 변경이 문제가 왜 되는가? Image에 color를 적용시킬 때`images` 의 상태 index를 활용해 color를 입히게 된다. 

즉, index가 변경이 되고, 변경이 되었을 때 color또한 갱신이 되어야 하는데 image의 경우 color가 다시 입혀지지 않는다…

현재

`updateImageColors` 함수를 통해 Image를 index를 기준으로 갱신하는게 아닌 다른 이미지가 사용하고 있지 않는 색상을 입히도록 구현한 상태이다.

`setColorToElements` 함수는 index를 기준으로 색상을 적용하는데 image에 색상 key가 없는 경우에만 색상을 입히게 되면서 색상이 갱신이 되는게 아니다. 

결론)

- index를 기준으로 색상을 입히지 않는다.
- State를 가지고 색상을 입혀야 한다.
- `updateImageColors` 와 `setColorToElememts` 의 색상 할당 동작을 동일하게 한다.

## 해결 과정

현재는 `setImages` 혹은 `setContainers` 함수 내부에 콜백함수의 매개변수로 참조하여 해당 변수를 활용해야 최신 상태의 state를 안전하게 가져올 수 있다. `image` 에 대한 상태를 가져오기 위해서 

`let currentImageList: Image[] = [];` 변수를 초기화 하고, `setImages` 의 콜백함수에서 최신 상태의 변수를 앞에서 초기화한 `currentImageList` 변수에 할당을 하여 최신 images의 상태를 가져와서 함수에서 활용할 수 있도록 하였다.

# IMAGE가 존재할 때 Container를 실행하면 Container시각화가 안되는 문제

## 문제  내역

- Docker의 Image가 존재할 때 해당 Image에 대해서 docker run을 하게 되면, 바로 애니메이션이 적용이 안되는 문제
- 또, 위의 과정을 거치고, docker ps나 docker images명령을 실행하면 애니메이션이 그제서야 적용이 된다.
- `hello-world`이미지의 경우에만 애니메이션이 적용됨

## 문제 원인

`alpine` 이나 `ubuntu` 와 같은 이미지를 run하게 되면 응답으로 빈 문자를 받게 된다. 받은 문자를 처리할 때 빈 문자인 경우에는 `updatevisualization` 함수가 동작하지 않기 때문이다.

## 해결 과정

```
export const handleEnter = async (
    term: Terminal,
    command: string,
    navigate: NavigateFunction,
    handleCommandError: (term: Terminal) => void,
    updateVisualization: (command: string) => Promise<void>
) => {
    if (!command) {
        term.write('\r\n~$ ');
        return;
    }

    if (command === 'clear') {
        handleClear(term);
        return;
    }

    const commandResponse = await requestCommandResult(command, navigate, handleCommandError, term);
    term.write('\r\n' + commandResponse);
    await updateVisualization(command);

    term.write('\r\n~$ ');
};
```

팀원 분들께 공유해 드렸다.

응답 문자를 바탕으로 처리하는 것이 아니라 statusCode로 처리하는 것이 좋을 것 같다는 답변을 받았다.

`axios` 의 경우 성공에 대한 statuscode가 아니라면 `Error` 로 만들어버리기 때문에 조건문은 따로 만들어줄 필요 없이 그냥 구현하면 됐다.

# Docker Run에 대한 문제

## 문제 내역 1

- 이미지가 없을 때 `docker run` 을 하게 되면, 이미지가 있을 때 `docker run` 명령 입력에 대한 동작을 하게 된다.

## 문제 원인

- 명령어를 처리하는 함수에서 맨 처음에 `image` 의 길이를 비교해서 처리하게 된다. image의 길이가 변하기 때문에 `docker pull` 의 상태 변화 동작을 한다.
- 이후, `docker create` 에 해당하는 상태 변화 동작을 진행하게 된다.

따라서, 2번의 상태 변화동작이 진행이 되고, 결국 동작은 `docker create` 의 동작만 수행하게 된다.

## 해결 과정

- image의 길이를 바탕으로 앞서 `setImages` 함수 내부에서 명령어를 판별하는 것을 `docker run` 의 명령어 정규표현식으로 그냥 pass해버리도록 하였다.

`const DOCKER_RUN_COMMAND_WITHOUT_IMAGE = /docker\s+run(\s|$)/;` 

위의 정규표현식에 매칭되는 명령어만

## 문제 내역 2

- 처음 컨테이너 생성 후 `docker run hello-world` 를 하게 되면 image는 잠깐 보였다 지워지고, contianer는 잘 보인다.
- 이후에는 또 잘 동작하는 문제
- console.log를 `handleAnimationComplete` 함수에서 찍어보니 애니메이션이 2개가 동작한 것으로 보인다.

## 문제 원인

- 2개가 찍히는 것은 애니메이션의 `props` 로 2번 함수를 전달했기 때문에 그랬음을 확인해서 중간의 `handle` 함수를 없앴다.
- 하지만, 그래도 image는 보였다가 없어지고, container는 잘 보이는 문제가 생겼다.

## 해결 과정

- Image State가 잘 관리되는가? 생각을 해보았다. setImages를 통해 렌더링 되는 데이터는 `pendingImage` 였고, 해당 데이터는 잘 갱신되지 못하는 상태였다. 조건문에 pendingImage를 갱신하는 코드를 넣어주니 잘 동작했다.

```tsx
if (
    currentContainers.length < newContainers.length &&
    currentImages.length < newImages.length
) {
    const elements = setColorToElements(currentImageList, newImages, newContainers);
    operation = DOCKER_OPERATIONS.CONTAINER_RUN;
    setPendingImages(elements.initImages);
}
```

# Container상태 변화 시 색상 안맞음 문제

## 문제 내역

- docker stop혹은 docker start 등의 container상태 변화 명령을 입력했을 때 container와 image의 색상이 맞지 않는 문제가 발생함
- 특정 과정에만 문제가 발생함
- nginx를 running으로 실행 후 stop하고, start하면 container의 색상이 바뀜

## 문제 원인

![image](https://github.com/user-attachments/assets/9102e9f2-7fea-4a71-ba5c-5793a672464a)

코드상에는 image와 container의 색상은 잘 맞춰지지만, 시각화에 있어서 동기화 된 색상이 잘 적용되지는 않는다.

살펴보니 최신 상태의 Image데이터를 기반으로 color를 입혀야 하는데 최신 상태의 Image를 통해 갱신한 것이 아니었다..

따라서, Container처리의 부분을

```tsx
setContainers((currentContainers) => {
    setImages((currentImages) => {
        if (currentContainers.length === newContainers.length) {
            if (isChangedContainerStatus(currentContainers, newContainers)) {
                setDockerOperation(DOCKER_OPERATIONS.CONTAINER_STATUS_CHANGED);
                const coloredContainers = updateContainerColors(
                    currentImages,
                    newContainers
                );
                setPendingContainers(coloredContainers);
                if (command.match(STATE_CHANGE_COMMAND_REGEX))
                    setAnimation((prev) => ({
                        isVisible: true,
                        key: prev.key + 1,
                    }));
                else setContainers(coloredContainers);
            }
            return currentImages;
        }
        let operation = null;
        if (
            currentContainers.length < newContainers.length &&
            currentImages.length < newImages.length
        ) {
            const elements = setColorToElements(currentImages, newImages, newContainers);
            operation = DOCKER_OPERATIONS.CONTAINER_RUN;
            setPendingImages(elements.initImages);
        } else if (currentContainers.length < newContainers.length)
            operation = DOCKER_OPERATIONS.CONTAINER_CREATE;
        else operation = DOCKER_OPERATIONS.CONTAINER_DELETE;
        const result = setColorToElements(currentImages, newImages, newContainers);
        setPendingContainers(result.initContainers);
        setDockerOperation(operation);
        setAnimation((prev) => ({
            isVisible: true,
            key: prev.key + 1,
        }));
        return currentImages;
    });

    return currentContainers;
});
```

위와 같이 처리하였다.

# 리팩토링 하기

## 리팩토링 내역

1. handleTerminalEnterCallback함수의 동작 방식을 `image` 와 `container` 의 길이 변화에 따라서 처리하는 것이 맞는 것인가?
2. 길이 변화에 따라서 한다면, image와 cotainer의 길이 비교를 통해 `명령어 상수` 를 만들어 반환해서 상수에 따른 상태 변화 동작을 수행하도록 해야한다.
3. 명령어에 따라서 처리한다면, `정규표현식` 을 만들고, 해당 명령에 따른 동작을 수행해야 한다.

## 과정

- `images` 와 `containers` State를 활용하여 갱신을 해가면서 시각화를 변경하려고 하였다. 하지만, 초기에 서버에 요청한 데이터들로 `setImages` , `setContainers` 를 했지만 반영이 되지 않아 시각화에 문제가 생겼다.

### 1. `useRef` 의 활용

→ `useRef` 를 활용하여 image와 container의 최신 state를 독자적으로 관리하도록 변경하였다.

결국 `if` 문 조건 분기를 통해 각각의 docker 명령어에 따라서 다른 동작을 하도록 변경하였고, 가독성이 더 좋아졌다.

```tsx
const handleTerminalEnterCallbackV2 = (data: Visualization, command: string) => {
  const { images: newImages, containers: newContainers } = data;
  const prevImages = imagesRef.current as Image[];
  const prevContainers = containersRef.current as Container[];
  // image Pull
  if (
      newImages.length > prevImages.length &&
      newContainers.length === prevContainers.length
  ) {
      const updatedImages = updateImageColors(newImages, prevImages);

      imagesRef.current = [...updatedImages];
      setPendingImages(updatedImages);
      setDockerOperation(DOCKER_OPERATIONS.IMAGE_PULL);
      setAnimation((prev) => ({
          isVisible: true,
          key: prev.key + 1,
      }));
  } else if (newImages.length < prevImages.length) {
      // docker rmi
      const updatedImages = updateImageColors(newImages, prevImages);

      imagesRef.current = [...updatedImages];
      setPendingImages(updatedImages);
      setDockerOperation(DOCKER_OPERATIONS.IMAGE_DELETE);
      setAnimation((prev) => ({
          isVisible: true,
          key: prev.key + 1,
      }));
  } else if (
      prevImages.length === newImages.length &&
      prevContainers.length < newContainers.length
  ) {
      // docker run의 경우(이미지가 있을 때)
      const updatedContainers = updateContainerColors(prevImages, newContainers);
      console.log('--------', updatedContainers);

      containersRef.current = [...updatedContainers];
      setPendingContainers(updatedContainers);
      setDockerOperation(DOCKER_OPERATIONS.CONTAINER_CREATE);
      setAnimation((prev) => ({
          isVisible: true,
          key: prev.key + 1,
      }));
  } else if (
      // docker run (이미지가 없을 때)
      prevImages.length < newImages.length &&
      prevContainers.length < newContainers.length
  ) {
      const { initImages, initContainers } = setColorToElements(
          prevImages,
          newImages,
          newContainers
      );

      imagesRef.current = [...initImages];
      containersRef.current = [...initContainers];
      setPendingImages(initImages);
      setPendingContainers(initContainers);
      setDockerOperation(DOCKER_OPERATIONS.CONTAINER_RUN);
      setAnimation((prev) => ({
          isVisible: true,
          key: prev.key + 1,
      }));
  } else if (prevContainers.length > newContainers.length) {
      // docker rm의 경우
      const updatedContainers = updateContainerColors(prevImages, newContainers);

      containersRef.current = [...updatedContainers];
      setPendingContainers(updatedContainers);
      setDockerOperation(DOCKER_OPERATIONS.CONTAINER_DELETE);
      setAnimation((prev) => ({
          isVisible: true,
          key: prev.key + 1,
      }));
  } else if (isChangedContainerStatus(prevContainers, newContainers)) {
      const updatedContainers = updateContainerColors(prevImages, newContainers);
      containersRef.current = [...updatedContainers];
      setPendingContainers(containersRef.current);
      setDockerOperation(DOCKER_OPERATIONS.CONTAINER_STATUS_CHANGED);
      setAnimation((prev) => ({
          isVisible: true,
          key: prev.key + 1,
      }));
  }
};
```

`useRef` 를 사용하여 전역적으로 상태를 관리하니 애니메이션 동작 후 containers와 images의 상태를 변화시키기 위한 `pendingImages` 와 `pendingContainers` 의 상태는 자연스레 사라졌다.

### 2. 상수 및 함수 파일 분리

1. Container와 Image에 입힐 `Colors` 배열과 Container의 상태 변화를 야기하는 `docker 명령어 정규표현식` 들을 `constant` 폴더의 `visualization.ts` 파일로 분리하였다.
2. 조건 분기에 따른 동작 (즉, Docker 명령어에 따른 동작)을 함수로 빼내어 모듈화 하였다.
3. 색상을 입히는 함수들(상태 변화를 야기하는 함수를 포함하지 않는 함수들)을 `utils` 폴더의 `visualizationUtils.ts` 파일로 분리하였다.

### 3. Container, Image타입 Visualization타입으로 통합하여 상태 관리

기존

```tsx
const [images, setImages] = useState<Image[]>([]);
const [containers, setContainers] = useState<Container[]>([]);

const imagesRef = useRef<Image[]>([]);
const containersRef = useRef<Container[]>([]);
```

개선

```tsx
const [elements, setElements] = useState<Visualization>({ images: [], containers: [] });
const elementsRef = useRef<Visualization>({ images: [], containers: [] });
```

위와 같이 State를 통합 관리하여 hooks관리를 덜 복잡하게 만들었다.

## 느낀점?

- 너무 비동기적으로 돌아가서 상태 관리가 힘든 부분에 대해서는 `따로 변수를 만들고 해당 변수에서 상태를 따로 관리하는 방법` 이 좋을 것 같단 생각이 들었다. 이번에는 `useRef` 를 통해 렌더링 되더라도 변수 데이터가 유지되도록 만들었다.
- React에서 상태를 너무 복잡하게 관리하면 코드 보기가 너무 어렵기 때문에 최대한 통합할 수 있는 부분은 통합하는게 좋다.
- 색상 문제와 관련하여 동적으로 변하는 데이터에서 지속적으로 고정시켜야 하는 부분(색상)이 존재한다면, `index` 를 기반으로 입히기 보단 기존의 데이터들을 기반으로 갱신하는 것이 가장 정확하다.