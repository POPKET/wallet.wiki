<?
require_once("./lib/config.php");
$cmd = $_POST['cmd'];
$num = $_POST['no'];
$board = $_POST['board'];
$name = $_POST['name'];
$title = $_POST['title'];
$content = trim($_POST['memo']);
$notice = $_POST['notice'];

backup_save_log($_POST['memo']);
backup_save_log($content);

if($cmd == "INS"){
	$sql = "INSERT INTO ex_coin_bbsdata SET ";
	$sql.= "board ='".$board."' ";
	$sql.= ",auth ='".$_SESSION['_USER_ID']."' ";
	$sql.= ",name ='".$name."' ";
	$sql.= ",title ='".$title."' ";
	$sql.= ",notice ='".$notice."' ";
	//$sql.= ",hidden ='".$hidden."' ";
	//$sql.= ",category ='".$category."' ";
	//$sql.= ",popdate ='".$popdate."' ";
	//$sql.= ",popsdate ='".$daterange[0]."' ";
	//$sql.= ",popedate ='".$daterange[1]."' ";
	$sql.= ",content ='".$content."' ";
	$sql.= ",ip ='".$_SERVER['REMOTE_ADDR']."' ";
	$sql.= ",writetime ='".mktime()."' ";
	$sql.= ",modifytime ='".mktime()."' ";
	//echo $sql;
	//echo die;
	$res=mysql_query($sql);
	backup_save_log($sql);
	if(!$res){
		show_msg("등록중 오류가 발생하였습니다.","admin.bbs.php");
	} else {
		show_msg("등록이 완료되었습니다","admin.bbs.php");
	}
} else if($cmd == "MOD"){
	$sql = "UPDATE ex_coin_bbsdata SET ";
	$sql.= "name ='".$name."' ";
	$sql.= ",title ='".$title."' ";
	$sql.= ",notice ='".$notice."' ";
	//$sql.= ",hidden ='".$hidden."' ";
	//$sql.= ",category ='".$category."' ";
	//$sql.= ",popdate ='".$popdate."' ";
	//$sql.= ",popsdate ='".$daterange[0]."' ";
	//$sql.= ",popedate ='".$daterange[1]."' ";
	$sql.= ",content ='".$content."' ";
	$sql.= ",ip ='".$_SERVER['REMOTE_ADDR']."' ";
	$sql.= ",modifytime ='".mktime()."' ";
	$sql.= ",modifyauth ='".$_SESSION['_USER_ID']."' ";
	$sql.= "WHERE board='".$board."' AND num=".$num;
	$res=mysql_query($sql);
	backup_save_log($sql);
	if(!$res){
		show_msg("등록중 오류가 발생하였습니다.","admin.bbs.php");
	} else {
		show_msg("수정 완료되었습니다","admin.bbs.php");
	}
} else if($cmd == "DEL"){
	
	$sql = "UPDATE ex_coin_bbsdata SET `deleted` = '1',modifytime ='".mktime()."',modifyauth ='".$_SESSION['_USER_ID']."' ";
	$sql .= "WHERE board='".$board."' AND num IN (".$num.") ";
	backup_save_log($cmd." ".$sql);
	$res = mysql_query($sql);
	if(!$res){
		//show_msg("등록중 오류가 발생하였습니다.","admin.bbs.php");
	} else {
		//show_msg("등록이 완료되었습니다","admin.bbs.php");
	}
}

exit;  
?>
