## lesson_scheduler_getAllDispJSON

### 機能概要
全ユーザー、練習日毎の状況をJSON形式でアウトプットする

### Output形式
```
{
   "header":["fieldname1","fieldname2","fieldname3"...,"yyyy/mm/dd","yyyy/mm/dd"...]
   "body":
   {
       "user_loginname":
       {
           "fieldname1":"val1",
           "fieldname2":"val2",
           "fieldname3":"val3",
           ･･･
           "yyyy/mm/dd":"status",
           "yyyy/mm/dd":"status",
           "yyyy/mm/dd":"status"
       }
   }
}
```
## lesson_scheduler_getAllLessonStatusJSON

### 機能概要
カレントユーザーの全練習に対する出欠情報の取得＆出欠更新

### 引数

| 引数 | IN/OUT | 内容 |
----|----|---- 
|$post|IN|出欠更新ページの$_POSTを渡すことで内部情報を更新する。省略時は取得のみ実施する|

### OUTPUT形式
```
{
   "custome post id":
   {
       "lesson_date":"練習日",
       "lesson_place":"練習場所",
       "lesson_time":"練習時間",
       "status":"出欠状況",
       "comment":"出欠に対するコメント"
   }
}
```