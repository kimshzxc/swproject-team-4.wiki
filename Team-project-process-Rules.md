# **Team project process Rules**
프로젝트를 진행 함에있어 아래의 규칙들을 반드시 준수해야한다.


## Commit 규칙
* Commit은 프로젝트 파일 전체가아닌 소스코드만 Commit 한다.
* Commit을 할때에는 아래의 형식에 따라서  Commit 한다.
* v0.x(내용)
* ex) v0.1(file control), v0.1(released final) ...

## Branch 규칙
* Master Branch에는 팀원간의 합으를 통행 release 될 코드를 제외하고는 어떠한 커밋도 하지 않는다.
* 새로운 Branch는 팀원과의 합으를 통해서만 만들 수 있다.(개인이 독단으로 만드는 것을 불허 한다)

## Code Style
* Tab: Visual Studio의 기본설정 유지
* 줄바꿈: 두줄이상 연속되는 줄바꿈은 하지 안는다.
* 중괄호: 함수가 시작되는 바로 밑 붙 중괄호를 시작한다.
~~~
void main()
{
	char a[101];
	cout << "포트번호:";
	cin >> a;

	udpServer(a);
}
~~~
