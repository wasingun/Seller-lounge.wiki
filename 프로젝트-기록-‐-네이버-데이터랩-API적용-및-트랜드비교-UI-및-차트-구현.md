# 진행사항

### 1. 쇼핑검색 탭
- 현재 UI와 API클라이언트의 HTTP 메소드만 구현해둔 상태.
- API Client를 통해 받은 Json 데이터를 Recycler View로 구현하는건 어렵지 않을 것으로 보이나, paging3를 추가로 학습 후 적용 예정

### 2. 트랜드 비교
- 트랜드 비교의 UI 및 결과값 구현 완료
- 결과값의 차트 그래프를 MPAndroidChart를 통하여 구현
- 차트 화면은 가로방향 스크롤이 가능하여, 차트자료를 편하게 읽을 수 있도록 구현


***

# 특이사항 및 문제해결

### 1. 트랜드 검색 화면의 입력정보가 유효하지 않을 경우 snackbar 메시지 구현
내용 : 조건이 어려운 것은 아니었으나, ViewModel 에서는 View의 UI를 직접 조작할 경우 객체지향 프로그래밍의 단일책임(SRP)에 어긋나고
의존성 역전(DIP)이 발생할 수 있어, 이에 맞춰 MVVM패턴을 설계하는 점에서 다소 고민하여 설계한 어려움이 있었음.

해결방안 : 메시지만 전달하도록 하고 Fragment에서 snackbar 메시지를 보여줄 수 있도록 구현

    // TrendComparisonFragment**
    private fun setIncorrectMessage() {
        viewModel.snackbarText.observe(viewLifecycleOwner, EventObserver { resourceId ->
            binding.btnSearch.showTextMessage(resourceId)
        })
    }
    
    // TrendComparisonViewModel**
    private fun isValidInfo(keyword: String, categoey: String, keywordCount: Int): Boolean {
        if (keyword.isNullOrBlank()) {
            _snackbarText.value = Event(R.string.announce_blank_keyword)
            return true
        } else if (categoey.isNullOrBlank()) {
            _snackbarText.value = Event(R.string.announce_blank_category)
            return true
        } else if (keywordCount > 5) {
            _snackbarText.value = Event(R.string.keyword_count_over)
            return true
        }
        return false
    }


### 2. MPAndroidChart 사용 및 데이터의 동적할당

내용 : MPAndroidChart에 대한 내용을 학습하는 중, 일반적인 내용은 데이터의 수동적인 입력방법만 확인할 수 있어
이를 API Client 통신결과에 따른 Json 데이터를 바탕으로 동적할당 하는 로직을 구현하는

해결방안 : 기본적인 데이터 입력방법을 학습 후, for반복문을 통하여 데이터를 분류하여 사용자가 입력한 값의 갯수만큼
로직을 구현하고 동적으로 데이터를 할당하였으며, 라인의 색상도 개별적으로 구별하여 볼 수 있도록 구현

    private fun setChartData(
        keywordResult: List<KeywordResult>,
        lineData: LineData
    ) {
        for (i in keywordResult.indices) {
            val colorList = listOf(Color.BLUE, Color.RED, Color.GREEN, Color.MAGENTA, Color.CYAN)
            val entries = mutableListOf<Entry>()
            val title = keywordResult[i].title
            val keywordDataRatio = keywordResult[i].data

            for (j in keywordDataRatio.indices) {
                entries.add(Entry(j.toFloat(), keywordDataRatio[j].ratio.toFloat()))
            }

            val dataSet = LineDataSet(entries, title)
            dataSet.color = colorList[i]
            lineData.addDataSet(dataSet)
        }
    }

![image](https://github.com/wasingun/Seller-lounge/assets/121553658/dd86b00c-6875-40ab-bf05-4cf28ec3149d)
