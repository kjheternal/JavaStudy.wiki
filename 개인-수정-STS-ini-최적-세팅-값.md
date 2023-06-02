# STS.ini
-startup<br>
plugins/org.eclipse.equinox.launcher_1.6.300.v20210813-1054.jar<br>
--launcher.library<br>
plugins/org.eclipse.equinox.launcher.win32.win32.x86_64_1.2.300.v20210828-0802<br>
-product<br>
org.springsource.sts.ide<br>
--launcher.defaultAction<br>
openFile<br>
-vm<br>
자바 JDK 설치 경로 ( 환경 변수가 제대로 잡혀있으면 안해도 됨 / zip 파일로 쓰고 있을 때는 여기에 경로 입력 )<br>
-vmargs<br>
-Dosgi.requiredJavaVersion=11<br>
-Dosgi.dataAreaRequiresExplicitInit=true<br>
-Xms1024m<br>
-Xmx2048m<br>
-XX:PermSize=256m<br>
-XX:MaxPermSize=512m<br>
-XX:NewSize=256m<br>
-XX:MaxNewSize=512m<br>
-XX:+UseG1GC<br>
--add-modules=ALL-SYSTEM<br>
-Dosgi.module.lock.timeout=10
# STS Preferences 설정
상단 메뉴 Windows -> Preferences <br>
General -> Show Heap Status 체크 <br>
STS 하단에 사용 중인 메모리 점유율 상태가 출력 됨 <br>
쓰레기통 아이콘 클릭 시 메모리 정리