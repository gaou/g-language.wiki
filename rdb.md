# 使い方 
sandy: /home/t98901ka/gbk2pg/ のPreludeのユーティリィティを用いて作成された。

sandyでデータベース名 genbank にて参照できる他、Web InterfaceによりSQLでも検索ができる。

現在 ecoli_MG1665 ecoli_O157usa ecoli_O157jpn

のテーブルが用意されている。

# データ型　



 
create table ecoli_O157jpn ( 
```
       num int primary key, 
       type text, 
       started int, 
       ended int, 
       direction text, 
       gene text, 
       function text, 
       EC_number text, 
       codon_start int, 
       transl_table int, 
       standard_name text, 
       product text, 
       note text, 
       db_xref text, 
       bound_moiety text, 
       exception text, 
       seq text, 
       translation text, 
       opt text, 
       var text, 
       tmp text 
```
); 
 
