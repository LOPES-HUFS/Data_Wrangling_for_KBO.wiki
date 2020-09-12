## 경기 일정 갱신하기

경기 일정은 파이썬에서 다음과 같은 코드로 가져올 수 있습니다.

```python
import game_info
import games
temp = game_info.get_month_game_info_until_now()
# games.get_data(temp[:1])
 this_month_games = games.get_data(temp)
```

만약 앞에서 저장한 이번 달 경기 자료를 `csv`형식으로 저장하고자 한다면 다음과 같이 하면 됩니다.

```python
temp_data = temp[['date','gameid']]
temp_data.to_csv("data/temp_schedule.csv", index = False)
```

이렇게 만든 것을 전제 자료와 합쳐보자.

```R
> library(tidyverse)
─ Attaching packages ──────────────────────────────────────────────────────────────────── tidyverse 1.2.1 ─
✔ ggplot2 3.3.0     ✔ purrr   0.3.4
✔ tibble  3.0.1     ✔ dplyr   1.0.0
✔ tidyr   1.1.0     ✔ stringr 1.4.0
✔ readr   1.3.1     ✔ forcats 0.5.0
─ Conflicts ───────────────────────────────────────────────────────────────────── tidyverse_conflicts() ─
✖ dplyr::filter() masks stats::filter()
✖ dplyr::lag()    masks stats::lag()
> dir("data")
[1] "all_player_list.csv"       "Hanhwa_game_id_sample.csv" "KBO_factor_list.csv"       "KBO_game_schedule.csv"     "kbo_player_info_new.csv"   "new_player_list_full.csv" 
[7] "renamed_player_list.csv"   "temp_schedule.csv"   
```

현재 `data`안에 들어있는 `KBO_game_schedule.csv`이 전체 자료다. 여기에 앞에서 모은 자료를 합쳐보자. 우선 두 자료를 다 읽는다. 지금 합치고자 하는 파일에는 2020년 9월 13일 일정까지 들어있다.

```R
> KBO_game_schedule <- read_csv("data/KBO_game_schedule.csv")
Parsed with column specification:
cols(
  date = col_double(),
  gameid = col_character()
)
> KBO_game_schedule
# A tibble: 6,892 x 2
       date gameid
      <dbl> <chr> 
 1 20100327 HTOB0 
 2 20100327 HHSK0 
 3 20100327 LGSS0 
 4 20100327 WOLT0 
 5 20100328 HHSK0 
 6 20100328 LGSS0 
 7 20100328 WOLT0 
 8 20100328 HTOB0 
 9 20100330 SKLG0 
10 20100330 OBWO0 
# … with 6,882 more rows
> temp_schedule <- read_csv('data/temp_schedule.csv')
Parsed with column specification:
cols(
  date = col_double(),
  gameid = col_character()
)
> temp_schedule
# A tibble: 43 x 2
       date gameid
      <dbl> <chr> 
 1 20200901 SSOB0 
 2 20200901 LGSK0 
 3 20200901 WONC0 
 4 20200901 LTHT0 
 5 20200901 KTHH0 
 6 20200903 WOOB0 
 7 20200903 NCSK0 
 8 20200903 SSLT0 
 9 20200903 LGKT0 
10 20200903 HTHH0 
# … with 33 more rows
> tail(temp_schedule)
# A tibble: 6 x 2
      date gameid
     <dbl> <chr> 
1 20200912 LGWO0 
2 20200913 HTOB0 
3 20200913 SKLT0 
4 20200913 HHSS0 
5 20200913 NCKT0 
6 20200913 LGWO0
```

이 두개를 합쳐보자. `dplyer` 패키지에 들어있는 `bind_rows()`을 사용해 보겠습니다. 물론 `bind_cols()`도 있습니다. 

```R
> bind_rows(KBO_game_schedule, temp_schedule)
# A tibble: 6,935 x 2
       date gameid
      <dbl> <chr> 
 1 20100327 HTOB0 
 2 20100327 HHSK0 
 3 20100327 LGSS0 
 4 20100327 WOLT0 
 5 20100328 HHSK0 
 6 20100328 LGSS0 
 7 20100328 WOLT0 
 8 20100328 HTOB0 
 9 20100330 SKLG0 
10 20100330 OBWO0 
# … with 6,925 more rows
```

이것을 합쳐 파일로 저장하는 방법은 다음과 같습니다. 주의할 점은 앞에서 모든 일정표를 가지고 자료를 다 다운받는 것을 확인한 후 합쳐주세요!

```R
KBO_game_schedule <- bind_rows(KBO_game_schedule, temp_schedule)
write_csv(KBO_game_schedule, "data/KBO_game_schedule.csv")
```