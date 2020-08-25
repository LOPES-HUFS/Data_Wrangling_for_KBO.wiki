
## 지금까지 진행 과정

```R
> con <- DBI::dbConnect(RSQLite::SQLite(), "test.db")
> pitcher <- tbl(con, "pitcher")
> pitcher
# Source:   table<pitcher> [?? x 27]
# Database: sqlite 3.30.1 [/Users/jaehwan/Documents/git/Data_Wrangling_for_KBO/test.db]
   선수명 포지션 팀    더블헤더 홈팀  원정팀  등판  이닝 restinning    승    패 무승부 세이브  홀드  삼진 `4사구`  실점  자책 투구수 피안타 피홈런  타수  타자  year month
   <chr>  <chr>  <chr>    <int> <chr> <chr>  <dbl> <int>      <int> <int> <int>  <int>  <int> <int> <dbl>   <dbl> <dbl> <dbl>  <int>  <int>  <dbl> <int> <int> <int> <int>
 1 샘슨   선발투수… 한화         0 넥센  한화     1.1     4          0     0     1      0      0     0     8       4     6     5    110      8     NA    21    25  2018     3
 2 김범수 불펜투수… 한화         0 넥센  한화     5.8     0          2     0     0      0      0     0     1       0     0     0     13      1     NA     3     3  2018     3
 3 심수창 불펜투수… 한화         0 넥센  한화     5.2     0          2     0     0      0      0     0     0       0     0     0     16      2     NA     4     4  2018     3
 4 박주홍 불펜투수… 한화         0 넥센  한화     6.6     0          2     0     0      0      0     0     0       0     0     0      3      0     NA     2     2  2018     3
 5 송은범 불펜투수… 한화         0 넥센  한화     7.8     0          2     0     0      0      0     0     0       0     0     0     14      1     NA     3     3  2018     3
 6 서균   불펜투수… 한화         0 넥센  한화     7.2     1          0     0     0      0      0     0     0       0     0     0     10      0     NA     3     3  2018     3
 7 박상원 불펜투수… 한화         0 넥센  한화     8.5     0          1     0     0      0      0     0     1       0     0     0      7      0     NA     1     1  2018     3
 8 휠러   선발투수… 한화         0 넥센  한화     1.1     7          0     1     0      0      0     0     7       2     1     1    105      4     NA    24    26  2018     3
 9 송창식 불펜투수… 한화         0 넥센  한화     8.9     0          1     0     0      0      0     0     1       0     0     0      5      0     NA     1     1  2018     3
10 박주홍 불펜투수… 한화         0 넥센  한화     8.1     0          1     0     0      0      0     0     1       0     0     0      6      0     NA     1     1  2018     3
# … with more rows, and 2 more variables: day <int>, week <int>
> batter <- tbl(con, "batter")
> batter
# Source:   table<batter> [?? x 27]
# Database: sqlite 3.30.1 [/Users/jaehwan/Documents/git/Data_Wrangling_for_KBO/test.db]
   선수명 포지션 팀    더블헤더 홈팀  원정팀 `1회` `2회` `3회` `4회` `5회` `6회` `7회` `8회` `9회` `10회` `11회` `12회`  안타  타수  타율  타점  득점  year month   day  week
   <chr>  <chr>  <chr>    <int> <chr> <chr>  <int> <int> <int> <int> <int> <int> <int> <int> <int>  <int>  <int>  <int> <int> <int> <dbl> <int> <int> <int> <int> <int> <int>
 1 이용규 중     한화         0 넥센  한화    2000  7003     0     0  7405     0  1019     0  2000      0      0      0     1     5  0.2      1     0  2018     3    24     5
 2 양성우 좌     한화         0 넥센  한화    7006     0  7107     0  1017     0  7002     0  7101      0      0      0     1     5  0.2      0     0  2018     3    24     5
 3 송광민 一     한화         0 넥센  한화    1017     0  1019     0     0  2000     0  7003     0      0      0      0     2     4  0.5      0     1  2018     3    24     5
 4 김태균 지     한화         0 넥센  한화    1011     0  1017     0     0  2000     0  1017     0      0      0      0     3     4  0.75     0     0  2018     3    24     5
 5 이동훈 주     한화         0 넥센  한화       0     0     0     0     0     0     0     0     0      0      0      0     0     0  0        0     0  2018     3    24     5
 6 하주석 유     한화         0 넥센  한화    1017     0  7005     0     0  7003     0  7100     0      0      0      0     1     4  0.25     1     0  2018     3    24     5
 7 최윤석 유     한화         0 넥센  한화       0     0     0     0     0     0     0     0     0      0      0      0     0     0  0        0     0  2018     3    24     5
 8 정근우 二     한화         0 넥센  한화    7104     0     0  2000     0     0  7102     0     0      0      0      0     0     3  0        0     0  2018     3    24     5
 9 정경운 二     한화         0 넥센  한화       0     0     0     0     0     0     0  2000     0      0      0      0     0     1  0        0     0  2018     3    24     5
10 호잉   우     한화         0 넥센  한화       0  1008     0  7101     0     0  1201     0  1018      0      0      0     3     4  0.75     0     2  2018     3    24     5
# … with more rows
> DBI::dbDisconnect(con)
```