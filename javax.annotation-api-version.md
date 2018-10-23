* 환경
  * jre version : 1.7
  * tomcat version : 8
* 오류 메시지
  * <code>java.lang.UnsupportedClassVersionError: javax/annotation/ManagedBean : Unsupported major.minor version 52.0</code>
* 처리
  * pom.xml 의 javax.annotation-api version을 1.2로 낮춘다.
  * 클래스는 1.7로 컴파일 되었지만 라이브러리가 1.8로 컴파일 된 버전이었다.