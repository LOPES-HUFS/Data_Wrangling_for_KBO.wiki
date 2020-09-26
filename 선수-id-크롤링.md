```
player_search_url = "https://www.koreabaseball.com/Player/Search.aspx?searchWord="

def searching(name):
    url = (f'{player_search_url}{name}')
    r = requests.post(url)
    try:
        soup = BeautifulSoup(r.text, "lxml")
        table = soup.find('table')
        table_rows = table.find_all('a')
        tds = table.find_all('td')
        temp = [parsing_player_table(table_row, tds) for table_row in table_rows]
        res = [{item['ID']:item} for item in temp]
    except:
        res = False
    return res

def parsing_player_table(table_row, tds):
    if str(table_row).split('/')[1] == 'Futures':
        status = 'Futures'
    elif str(table_row).split('/')[2] == 'Retire':
        status = '은퇴'
    else:
        status = 'KBO'
    player_id = str(table_row).split('playerId=')[1].split('">')[0]
    #team = tds[2].get_text()
    name = table_row.get_text()
    return{"ID":player_id, "이름":name, "현재 상태":status}

def searching_players(players_list):
    total = []
    error_list =[]
    
    for name in players_list:
        temp = searching(name)
        if len(temp) == 0:
            error_list.append(name)
        else:
            total += temp
    return {"list":total, "error_list":error_list}


def request_birth(id):
    '''
    input(int): id는 선수 id로  
    '''
    url = f"https://www.koreabaseball.com/Record/Player/HitterDetail/Total.aspx?playerId={id}#null"
    response = requests.get(url) 
    print(response.status_code)
    soup = BeautifulSoup(response.text, 'lxml')
    return soup.find_all("span")[7].text


newbatterdata = pd.read_csv("./sample/KBO_batter_data_full.csv")

newpitcherdata = pd.read_csv("./sample/KBO_pitcher_data_full.csv")

player_list = pd.DataFrame(newbatterdata["선수명"].unique(),columns=["이름"])

player_list = player_list.append(pd.DataFrame(newpitcherdata['선수명'].unique(),columns=["이름"]))
raw_data = pd.read_csv("/Users/choosunsick/Desktop/kbo_py/new_player_list.csv")
renamed = pd.read_csv("/Users/choosunsick/Desktop/kbo_py/sample/renamed_player_list.csv")

newname = [i for i in player_list['이름'] if i not in list(raw_data.이름)]
playerlist = list(raw_data["이름"])
playerlist.extend(newname)
newname_list =[i for i in playerlist if i not in list(renamed['before_name'])]
newname_list.extend(list(renamed["rename"]))


player_dict_list = searching_players(newname_list)

for i in player_dict_list["list"]:
    print(i)
    if i!=None:
        player_lists.append(i)

player_id_df = pd.DataFrame() 

for i in player_lists:
    player_id_df=player_id_df.append(pd.DataFrame(i).transpose())

player_id_df = player_id_df.drop_duplicates()
player_id_df = player_id_df.sort_values(by=['이름'])
player_id_df.index = range(0,len(player_id_df))

birth=[request_birth(i) for i in player_id_df.ID]

player_id_df['생년월일'] = birth
player_id_df["samename_check"] = ""
```
