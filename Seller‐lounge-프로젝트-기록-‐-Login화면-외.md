# 진행사항

### 1. Login 화면 특이사항
- 특별히 어렵거나 특이사항은 없었으나, 로그인 화면 구현을 위한 파이어베이스 프로젝트 생성 및 Authentication생성 작업이 필요했음.
- 로그인 화면 구현 자체는 어렵지 않았으나, 1개의 Activity에 모든 화면을 구성할 예정이기 때문에 Login화면에 Bottom navigation을 숨기도록 추가 구현이 필요

### 2. 상품검색 및 트랜드 비교 (진행 중)
- 화면 UI및 API 클라이언트 구현 완료
- 상품검색과 트랜드비교의 API 클라이언트 생성완료 및 Data class를 생성하여 통신여부 확인 완료

***

# 특이사항 및 문제해결
### 1. API클라이언트 구현 문제

내용 : 구현 중, 검색기능의 Data class를 문서를 바탕으로 생성하였으나, 문서상에 안내된 데이터구조와 달라 응답결과에 Null을 반환하는 사항이 발생함
해결방법 : OkHttpClient의 로그를 통해 데이터클래스를 다시 구성하여 문제를 해결.

![image](https://github.com/wasingun/Seller-lounge/assets/121553658/5fb055b5-866f-4eb6-be20-a7587cecdb2f)

(사진 : 네이버 오픈 API 쇼핑검색 문서중 일부)
상단의 이미지는 네이버 오픈API의 문서이며, xml기준으로 안내되어있어 Json으로 확인할 수 없었으나, OkHttpClient의 로그를 아래의 이미지와 같이 확인하여 Data Class 수정완료

![image](https://github.com/wasingun/Seller-lounge/assets/121553658/7bfb5351-a900-43fa-95dc-b058fd1e1989)

(사진 : 데이터 통신 연결 이후 Data class 구조 파악을 위한 Log내용 확인)


### 2. 드롭다운 구현
내용 : 처음 구현해보는 드롭다운 컴포넌트 구현에 대한 컴포넌트 확인 및 드롭박스의 배경색상 변경
해결방법 : 
- Material Design의 Exposed dropdown menu확인하여 구현
(공식문서 링크 : https://m2.material.io/components/menus#exposed-dropdown-menu)
- 배경색상은 해당 components에서 수정할 수 있는 Attribute가 없어 fragment에서 구현
    
적용 코드 : 

    binding.tvSelectedSort.setDropDownBackgroundDrawable
        ColorDrawable(ContextCompat.getColor(requireContext(),R.color.white))
    )

### 기타 특이사항 및 메모

- 화면 구현에 필요한 paging3 및 MpAndroidChart 학습 필요