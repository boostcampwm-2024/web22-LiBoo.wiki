# [React-Query] useQuery속성 : onError

카테고리: 트러블슈팅
상태: 작성 완료
작성자: 홍창현
작성일: 2024년 12월 2일
tag: react-query

## 🚨 문제 상황

### 잘못된 Id값으로 페이지를 접근하는 경우 채팅창을 포함한 모든 컴포넌트를 가려야 하는 상황

## 🏃 해결 과정

이를 해결하기 위해 `useQuery`에서 Error 핸들링을 하기로 결정

일단, ErrorBoundary를 활용하여 Error시 보여줘야할 컴포넌트 선정

### 1차 해결 과정

`onError`는 더이상 사용할 수 없는 속성

- **`throwOnError`** 사용

```tsx
export const useClientLive = ({ liveId }: { liveId: string }) => {
  return useQuery<ClientLiveResponse, Error>({
    queryKey: ['clientLive'],
    queryFn: () => fetchLive({ liveId }),
    refetchOnWindowFocus: false,
    initialData: { info: {} as ClientLive },
    // onError는 더이상 제공하지 않음
    onError: (error: Error) => {
      // 에러코드
    },
    throwOnError: true,
  });
};
```

다시 생각해보니 `ClientView`에서 에러처리를 하는 것이 아닌 `ClientPage`에 접근하자마자 주소창의 `id`를 보고 유효한 `id`인지 판단하는 것이 옳은 것임을 판단

→ 기존의 `ErrorBoundary`를 삭제하고 `ErrorPage`로 라우팅 하도록 수정

### 2차 해결 과정

- `liveId` 값이 옳지 않은 값의 경우 에러

https://github.com/user-attachments/assets/6a4e1ae9-85f3-46d2-8734-658fe01c9df3

영상에는 길게 담기지 않았지만, 결과를 받아오는데 까지 오랜 시간이 걸림

### query기본값 설정이 retry가 3

```tsx
const defaultOptions: DefaultOptions = {
  queries: {
    retry: 3,
    refetchOnMount: true,
    refetchOnReconnect: true,
    refetchOnWindowFocus: true
  }
};
```

- retry값을 0으로 수정

```tsx
export const useClientLive = ({ liveId }: { liveId: string }) => {
  return useQuery<ClientLiveResponse, Error>({
    queryKey: ['clientLive'],
    queryFn: () => fetchLive({ liveId }),
    refetchOnWindowFocus: false,
    initialData: { info: {} as ClientLive },
    throwonError: true,
    retry: 0,
  });
};
```

## ✅ 문제 해결

- 고차함수를 사용해서 ClientPage를 감싸고 유효하지 않은 id를 기입 시에 errorPage로 이동

```tsx
function ClientPageComponent() {
  return (
    <>
      <Header />
      <ClientContainer>
        <AsyncBoundary pendingFallback={<></>} rejectedFallback={() => <PlayerStreamError />}>
          <ClientView />
          <ClientChatRoom />
        </AsyncBoundary>
      </ClientContainer>
    </>
  );
}

const ClientPage = withLiveExistCheck(ClientPageComponent);

export default ClientPage;
```

```tsx
export default function withLiveExistCheck<P extends object>(WrappedComponent: ComponentType<P>) {
  return function WithLiveExistCheckComponent(props: P) {
    const { id: liveId } = useParams();
    const navigate = useNavigate();

    const { data: isLiveExistData } = useCheckLiveExist({ liveId: liveId as string });
    const isLiveExist = isLiveExistData?.existed;

    useEffect(() => {
      if (!isLiveExist) {
        navigate('/error');
      }
    }, [isLiveExistData]);

    return <WrappedComponent {...props} />;
  };
}
```