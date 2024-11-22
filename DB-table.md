## Rule

- CamelCase를 따른다.
- ID, 축약어( ex. ISBN)은 모두 대문자로 작성한다.

### RelationName

| Attribute| DataType| constraint |
| -------   |  ------- |  --------- |
| ex) ID   | int    | primary key     |
---

### userTable

| Attribute| DataType| constraint |
| -------   |  ------- |  --------- |
| ID   | int    | primary key     |
| nickname   | varchar    | not null     |
| email  | varchar    | not null     |
| uid   | varchar    | not null     |

### bookTable

| Attribute| DataType| constraint |
| -------   |  ------- |  --------- |
| ID   | int    | primary key     |
| name   | varchar    | not null     |
| author   | varchar    | not null     |
| publisher   | varchar    | not null     |
| year   | varchar(4)    | not null     |
| desc   | text    | not null     |
| image   | text    | not null     |

### followerTable

| Attribute| DataType| constraint |
| -------   |  ------- |  --------- |
| followerID   | int    | primary key, foreign key     |
| followeeID   | int    | primary key, foreign key     |

### followerRequestTable

| Attribute| DataType| constraint |
| -------   |  ------- |  --------- |
| senderID   | int    | primary key, foreign key     |
| receiverID  | int    | primary key, foreign key     |

### bookKeywordTable

| Attribute| DataType| constraint |
| -------   |  ------- |  --------- |
| bookID | int    | primary key, foreign key     |
| keyword  | text   |      |

### bookReviewKeywordTable

| Attribute| DataType| constraint |
| -------   |  ------- |  --------- |
| bookID   | int    | primary key, foreign key     |
| keyword  | text |      |

### groupTable

| Attribute| DataType| constraint |
| -------   |  ------- |  --------- |
| groupID   | int    | primary key     |
| groupName  | varchar(100)   |      |
| groupDescription  | varchar   |      |
| adminID  | int   |      |

### groupMemberTable

| Attribute| DataType| constraint |
| -------   |  ------- |  --------- |
| groupID   | int    | primary key, foreign key     |
| memberID  | int    | primary key, foreign key     |

### reviewTable

| Attribute| DataType| constraint |
| -------   |  ------- |  --------- |
| ID   | int    | primary key     |
| userID  | int   | foreign key     |
| bookID  | int   | foreign key     |
| rating  | float   | rating>=0 and rating <=5     |
| review| text   |      |
| quote| text   |      |
| reviewDate| timestamp   |      |

### reviewCommentTable

| Attribute| DataType| constraint |
| -------   |  ------- |  --------- |
| commentID   | int    | primary key     |
| reviewID  | int   | foreign key     |
| userID | int   | foreign key     |
| comment  | text   |     |
| commentDate| timestamp   |      |

### reviewVisibilityTable

| Attribute| DataType| constraint |
| -------   |  ------- |  --------- |
| reviewID   | int    | primary key, foreign Key    |
| visibilityLevel  | enum   | ('public','private')default 'public'     |

### groupVocabularyTable

| Attribute| DataType| constraint |
| -------   |  ------- |  --------- |
| ID   | int    | primary key    |
| vocabulary   | varchar    |     |

### groupQuestionCandidateTable


| Attribute| DataType| constraint |
| -------   |  ------- |  --------- |
| ID | int    | primary key    |
| groupID | int    | foreign key    |
| vocabularyID | int    | foreign key, nullable    |
| question | text    |     |


### groupQuestionQuotationTable

| Attribute| DataType| constraint |
| -------   |  ------- |  --------- |
| questionID | int    | primary key, foreign key    |
| userID | int    | primary key, foreign key    |
| bookID | int    | foreign key    |
| quotation | text    |     |

### recommendBookTable

| Attribute| DataType| constraint |
| -------   |  ------- |  --------- |
| questionID | int    | primary key, foreign key    |
| userID | int    | primary key, foreign key    |
| bookID | int    | primary key, foreign key    |


### groupQuestionHistoryTable


| Attribute| DataType| constraint |
| -------   |  ------- |  --------- |
| ID | int    | primary key    |
| groupID | int    | foreign key    |
| vocabularyID | int    | foreign key, nullable    |
| question | text    |     |
| timestamp | timestamp    |     |


### recommendBookHistoryTable

| Attribute| DataType| constraint |
| -------   |  ------- |  --------- |
| questionHistoryID | int    | primary key, foreign key    |
| userID | int    | primary key, foreign key    |
| bookID | int    | primary key, foreign key    |


### reviewRecommendBookTable

| Attribute| DataType| constraint |
| -------   |  ------- |  --------- |
| reviewBookID | int    | primary key, foreign key    |
| userID | int    | primary key, foreign key    |
| recommendBookID | int    | primary key, foreign key    |





