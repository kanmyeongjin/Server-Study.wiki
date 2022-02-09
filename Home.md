SunOS를 사용하면서 배운것
솔라리스10 버전부터 바뀐 SMF도입으로 데몬 관리 방법이 이전과 달라졌다.
사용하는 명령어는 svcs, svcadm , svccfg, inetadm 4가지가 있다.
그중에서 나는 svcs와 svcadm을 주로 사용했다.
svcs : 서비스의 상태 보기
svcadm : 서비스의 동작제어
svccfg : 서비스 환경설정
inetadm : 서비스중 /network/로 시작하는 inet관련 서비스 제어

여기서 나는 svcs로 검색하면 서비스가 maintenance로 되어있는 서비스가 있는데 
이 상태의 서비스는 svcadm clear로 서비스를 죽일 수 있다.

내가 필요한 프로세스는 inetd.conf에 추가되어있어 슈퍼데몬이 관리하고 있는데
서비스관리에서 서비스를 재시작 해서 새로 바뀐 프로세스를 적용할 수 있었다.

"svcadm clear 서비스명"으로 서비스를 죽이고
"svcadm enable 서비스명"으로 다시 online상태로 만든 후 
"pkill -HUP inetd"로 재시작
"inetconv -i /etc/inet/inetd.conf"를 솔라리스 10부터 꼭 해주어야 변경사항이 적용된다.

관련 링크
[서비스 관리 데몬 사용법](https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=hymne&logNo=221604962815)

[inetd 사용법](https://febriz81.tistory.com/63)

