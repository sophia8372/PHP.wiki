```php
<?php
    include ("connsq.php");  //insert 資料庫連接 
//include插入，插入再讀取檔案，錯誤警告，引不到檔案會出現錯誤訊息，但程式不會停止，warning，引入動態內容，判斷式或迴圈，可以回傳值
//require置換，先執行再回傳結果，錯誤跳離，引不到檔案會出現錯誤訊息，而且程式會停止執行，會停止成式運作，引入靜態內容，使用頻率高，不行回傳值
//include.require->檔案不存在(路徑錯誤)
//include_once.require_once->檔案是否重複引入

//使用prepare列出 category表 "所有"id,name
    $sql = "select * from category;";
    $result = $dsn->prepare($sql);
    $result->execute();
    while($res = $result->fetch()){
        echo "<ul><li>" . $res["id"] ."";
        echo " : ";
        echo "{$res['name']}</li></ul>";
    }

//使用prepare id=? 列出 category表 "第一個" id,name
    $sql = "select * from category where id=?";
    $result = $dsn->prepare($sql);
    $result->execute(array("category_id_01"));
    while($res = $result->fetch()){
        echo "<ul><li>" . $res["id"] ."";
        echo " : ";
        echo "{$res['name']}</li></ul>";
    }


//使用prepare id=? 、 function 列出 category表 "第一個" id,name
    $sql = "select * from category where id=? and name=?";
    //$rs = executeSQL($sql,array("category_id_01","Category 01 - Name"));
    db::getConnect('sqlite:/xampp/htdocs/db_en.sqlite3');
    $rs = db::execcuteSQL($sql,array("category_id_01","Category 01 - Name"));
    if(empty($rs)){
        echo "No data","\n";
    }
    var_dump($rs);
    foreach ($rs as $row){
        echo "<ul><li>" . $row["id"] ."";
        echo " : ";
        echo "{$row['name']}</li></ul>";
    }
    //$rs = get($sql,$id);  //function get
    //$rs = get1($sql,$id);  //function get1
    //exit();


?>

<?php
//使用query列出 attachment、category、faq、field_alias、field_tips表 "所有" id,name
    echo "<br>attachment<br>";
    foreach ($dsn->query('SELECT * FROM attachment') as $row){
        echo "<ul><li>" . $row["id"]. " " . $row["name"]. "</li></ul>";
    }

    echo "<br>category<br>";
    foreach ($dsn->query('SELECT * FROM category') as $row){
        echo "<ul><li>" . $row["id"]. " " . $row["name"]. "</li></ul>";
    }

    echo "<br>faq<br>";
    foreach ($dsn->query('SELECT * FROM faq') as $row){
        echo "<ul><li>" . $row["id"]. " " . $row["name"]. "</li></ul>";
    }

    echo "<br>field_alias<br>";
    foreach ($dsn->query('SELECT * FROM field_alias') as $row){
            echo "<ul><li>" . $row["id"]. " " . $row["name"]. "</li></ul>";
    }

    echo "<br>field_tips<br>";
    foreach ($dsn->query('SELECT * FROM field_tips') as $row){
        echo "<ul><li>" . $row["id"]. " " . $row["name"]. "</li></ul>";
    }

?>

<?php

//使用query sqlite 調出所有資料表的名稱，不包含_、::、setting的資料表，每個調出資料表 顯示"所有"id,name
    $tables = array();

    foreach($dsn->query("SELECT name FROM sqlite_master WHERE type='table' AND name not like '%::%' AND name not like '%\_%'ESCAPE'\' AND name not like 'setting' ORDER BY name;") as $row){
        $tables[] = $row['name'];
    }
    //var_dump($tables);

    foreach($tables as $table){
        $sql = "SELECT id,name FROM {$table}";
        echo "<ul>{$table}</ul>";
        foreach ($dsn->query($sql) as $row){
            echo "<li>" . $row["id"]. " " . $row["name"]. "</li>";
        }
    }



//使用prepare sqlite 調出所有資料表的名稱，不包含_、::、setting的資料表，最下面<ul></ul>顯示"所有"id,name
    $sql = "SELECT name FROM sqlite_master WHERE type='table' AND name not like '%::%' AND name not like '%\_%'ESCAPE'\' AND name not like 'setting' ORDER BY name;";
    $result = $dsn->prepare($sql);
    $result->execute();
    //$res = $result->fetchAll(PDO::FETCH_ASSOC);
    //var_dump($res);
    //$rs = $res;
    while($res = $result->fetch(PDO::FETCH_ASSOC)){
        $re = $res['name'];
        $sql = "SELECT id,name FROM {$re}";
        echo "<ul>{$re}</ul>";
        $r = $dsn->prepare($sql);
        $r->execute();
        //var_dump($r);
        while($a = $r->fetch(PDO::FETCH_ASSOC)){
            echo "<ul><li>" . $a["id"] ."";
            echo " : ";
            echo "{$a['name']}</li></ul>";
        }
    }



//使用"function"把prepare連結包成一個，prepare sqlite調出資料表名稱，最下面<ul></ul>顯示"所有"id,name
    $sql = "SELECT name FROM sqlite_master WHERE type='table' AND name not like '%::%' AND name not like '%\_%'ESCAPE'\' AND name not like 'setting' ORDER BY name;";
    $rs = getRows($sql);  //function


?>


<ul>
<?php foreach($rs as $row):?>
<li><?=$row?><ul>
<?php $SQL = "SELECT id,name FROM {$row}";?>
<?php foreach ($dsn->query($SQL) as $row ):?>
<li><?=$row["id"]?>:<?=$row["name"]?></li>
<?php endforeach;?>
</li></ul>
<?php endforeach;?>
</ul>
```