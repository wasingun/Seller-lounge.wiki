# 진행사항

### 1. 글쓰기 화면 레이아웃 구현

- 레이아웃을 구성하는데 있어 사진첨부 파일과 문서첨부 파일에 대한 뷰를 배치하는게 까다로웠으며,
게시판 기반의 디씨인사이드의 레이아웃을 참조하여 사진 및 문서의 첨부파일 목록형 뷰를 아래쪽에 배치하기로 결정

### 2. 사진파일 및 문서파일 첨부 구현

- 사진파일 및 문서파일 접근에 대한 API기능을 어렵지 않게 구현하였으나 첨부된 파일을 화면상에서 어떻게 표시할지 고민한 결과,
각각의 목록형 뷰에 이미지, 파일명으로 Recycler view를 생성

![image](https://github.com/wasingun/Seller-lounge/assets/121553658/09113456-e01b-48d7-992d-ec6c69427b41)

***

# 특이사항 및 문제 해결

### 드롭다운의 리스트 변경
내용 : 기존에 드롭다운 리스트를 Strings 리소스에서 관리하였으나, 
해당 카테고리 요소들은 enum class와 동일하여, 드롭다운 리스트를 Enum class에서 참조하도록 수정

<img width="339" alt="image" src="https://github.com/wasingun/Seller-lounge/assets/121553658/0fb21c27-69c4-4421-a1a4-ccd40d6f5630">

(이미지 : 수정 전 Strings 리소스에서 선언한 array)

<img width="692" alt="image" src="https://github.com/wasingun/Seller-lounge/assets/121553658/b9752fe1-259f-47ef-b872-41e1b175e41a">

(이미지 : 수정 후 category변수 선언 후 enum class에서 참조하도록 수정)