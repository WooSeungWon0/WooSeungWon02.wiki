1.국가공간정보포탈에 들어가 부산광역시 SHP 파일을 다운받는다
![진짜1번](https://github.com/WooSeungWon0/WooSeungWon02/assets/144009220/ff98831f-004c-4483-b846-b722eb6fcf5a)

2.QGIS에 다운받은 SHP파일을 업로드하고 OpenStreetMap을 같이 적용시킨다
![2](https://github.com/WooSeungWon0/WooSeungWon02/assets/144009220/5861f925-c387-4f8c-be59-0c0f61b70b6a)

3.부산에 해당하는 속성테이블을 확인하고 폰트가 깨져 인코딩을 EUC-KR로 수정한다
![4](https://github.com/WooSeungWon0/WooSeungWon02/assets/144009220/c78f75c8-86eb-4c19-a6c8-7472aabfcbf2)

4.공공데이터포탈에 접속해 지도에 표시할 부산광역시 종합병원현황 파일을 다운받는다.
![3](https://github.com/WooSeungWon0/WooSeungWon02/assets/144009220/08ffe12f-33df-42e8-87eb-a6ba8473115c)

5.종합병원현황 테이블에 구가 아닌 도로명주소가 표기되어있어 그에 해당하는 구로 수정하고 부산의 테이블과 병원현황의 테이블을 조인시킨다
![점 찍힌 지도](https://github.com/WooSeungWon0/WooSeungWon02/assets/144009220/17e5332b-51ef-4ddc-8568-030088a6e886)

6.지오래퍼런싱을 위해 인터넷에 부산지도를 다운받는다.
![부산시_지도3](https://github.com/WooSeungWon0/WooSeungWon02/assets/144009220/f764ec6a-3089-49f0-81b4-62baeaeca034)

7.레이어>자리참조자에 들어와 부산시 지도를 불러오고 지상기준점 10개를 지정한다. 
![점찍어 비교](https://github.com/WooSeungWon0/WooSeungWon02/assets/144009220/97503c4f-2258-4465-9197-362006f03cf5)

8.지오래퍼런싱을 실행한후 지도에 덮힌 최종결과를 확인한다.
![최종](https://github.com/WooSeungWon0/WooSeungWon02/assets/144009220/e727a414-aeaa-4cc1-b3ce-c8d3eb53945c)

지상기준점을 찍는 과정에서 정확한 위치를 알지 못했기에 지오래퍼런싱을 한 결과에서 좌측으로 조금 치우친 지도가 결과가 나오게 된 것 같습니다.