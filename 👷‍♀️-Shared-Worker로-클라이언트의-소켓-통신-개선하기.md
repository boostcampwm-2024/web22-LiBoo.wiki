자세한 문제 해결 과정은 [블로그](https://velog.io/@gominzip/Shared-Worker%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%9C-%EC%8B%A4%EC%8B%9C%EA%B0%84-%EC%B1%84%ED%8C%85%EC%9D%98-%EC%86%8C%EC%BC%93-%ED%86%B5%EC%8B%A0-%EA%B0%9C%EC%84%A0%EA%B8%B0)에서 확인 가능합니다.

# 개선 계기

기존 채팅의 소켓 통신의 경우, `채팅방 컴포넌트가 마운트`될 때마다 새로운 `connect`가 이루어지고 `언마운트 시 disconnect`를 진행했습니다.

또한 ‘유저가 작성한 채팅 하이라이트’ 기능을 위해 통신 과정에서 userId를 주고받고 있었습니다.
![image](https://github.com/user-attachments/assets/39ac2fdf-53dc-4033-bf00-1b358b6fe605)
**이로 인해 아래와 같은 부분에서 개선이 필요해졌습니다.**

- **`성능적 측면`** : 채팅방 컴포넌트가 마운트될 때마다 새로운 connect가 이루어지고 언마운트 시 disconnect를 진행 → 불필요한 소켓 리소스 낭비
- **`보안적 측면`** : ‘유저가 작성한 채팅 하이라이트’ 기능을 위해 통신 과정에서 userId를 주고받고 그대로 네트워크 탭에 노출됨 → userId 탈취 위험
- **`사용자 경험 측면`** : 여러 탭으로 채팅 시 동일한 닉네임이 아니라 각 탭마다 다른 닉네임이 부여됨 → 사용자 경험 저해

# 어떻게 개선해볼까?

## [개선안 1] 전역 상태로 Socket 저장하기
![image](https://github.com/user-attachments/assets/6693899e-3e3c-4358-ba5b-f3aac226aa81)
![image](https://github.com/user-attachments/assets/af1d960a-8f9c-4675-957a-6615c964aafa)
## [개선안 2] Shared Worker Thread에 Socket 저장

**관련 자료**
- [다중 탭에서 하나의 소켓을 공유할 수 있을까?](https://www.notion.so/147673f3719e80218123c95b03eafe3d?pvs=21)

따라서 소켓 연결을 효율적으로 관리하기 위해 **Shared Worker**를 활용했습니다.

Shared Worker는 여러 브라우저 탭이나 스레드에서 동일한 Worker를 공유할 수 있으므로, 소켓 연결을 중앙에서 관리할 수 있는 구조로 개선할 수 있었습니다.
![image](https://github.com/user-attachments/assets/0aa323f7-bc7d-417a-ae34-2f42a0767833)
![image](https://github.com/user-attachments/assets/6ea253b1-c4fe-4303-bf4a-ede6c5ae3e5c)
