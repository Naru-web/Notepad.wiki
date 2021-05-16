
# ***수정사항***

***


##   주사위 게임

어려웠던점

**1**.Dice 객체를 싱글톤으로 교체하여 for문으로 
생성자 생성시  메모리를 아끼려 했으나,
출력로직을 구현하는데 어려움을 느낌(순서)

수정 - 이차원 배열로  구현하여 
여러 상대를 각각 배열에 저장하기로함

**2**.User vs Com(다수) 비교시 최고 값을 가진 컴퓨터 점수 찾아내기
 
수정 - 이것 저것 해보다가 정렬 전에 배열에 
가장 큰 값 인덱스 값을 구해놓고 출력시 인덱스를 가진 배열의 값과
사용자 값을 비교하여 결과 출력 

for (int i = 0; i < comResult.length - 1; i++) {
	if (comResult[i] > comResult[i + 1]) {
		index = i;				
} 


***


## 가위바위보 게임

1. 사용자 점수를 통해서 랭킹을 5위 까지 보여주는 로직 구현시
 인덱스 값을 초과하면 ArrayindexoutOfBoundException 발생
   
**수정**- rankingIndex++; 를 제약없이 두었기 때문에 
         인덱스가 배열의 범위를 초과하여 벗어난 순간 오류가 뜸
      
if(rankingIndex == 4) {
        rankingUpdate(winNumber, name);
	}else if(rankingIndex < 4){					
	rankingIndex++;
	}
        bubleSort();

와 같이 배열의 길이 5가 넘지 않게 구현후 정렬한뒤 
인덱스가 4일때는  rankingUpdate(); 메소드를 호출
배열의 끝에(꼴등점수) 에 값을 덮어쓴뒤 다시 정렬을 불러오는 로직으로 구현.

***


## 성적표 출력

1. Serive 구현체와 viewer 클래스가 기능이 겹침, 불필요하게 생성자 주입이 늘어남

**수정** - 생성자 주입을 최소하기 위해 Viewer 를 삭제 , service 클래스에 기능을 인계하여
       model : student , score
       Controller : repository 
       Viewer : Service
       클래스에 각각 나누어 관리 훨씬 더 역할과 기능이 깔끔해졌음 

