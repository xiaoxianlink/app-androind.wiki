# 小仙车务APP服务器端更新日志

> 2016-6-1 APP2.0
=======================================================
1. Application/Admin_new/Controller/XitongController.class.php
    - yhedit_post()方法替换
            $id = $_REQUEST['id'];
	    $sort = $_POST ['sort'];
	    $bank_name = $_POST ['bank_name'];
	    $state = $_POST ['state'];
	    if($sort == ''){
	        $this->error("排序不能为空！");
	    }
	    if($bank_name == ''){
	        $this->error("银行名称不能为空！");
	    }
	    $config = array (
	        'FILE_UPLOAD_TYPE' => sp_is_sae () ? "Sae" : 'Local', // TODO 其它存储类型暂不考虑
	        'rootPath' => './' . C ( "UPLOADPATH" ),
	        'savePath' => './file/',
	        'maxSize' => 2097152, // 2M
	        'saveName' => array (
	            'uniqid',
	            ''
	        ),
	        'exts' => array (
	            'jpg',
	            'png',
	            'jpeg'
	        ),
	        'autoSub' => false
	    );
	    $upload = new \Think\Upload ( $config ); //
	    $info = $upload->upload ( $_FILES );
	    $data = array (
	        "sort" => $sort,
	        "bank_name" => $bank_name,
	        "bank_img" =>  'file/'.$info ['bank_img'] ['savename'],
	        "state" => strtr ( $state, "，", "," )
	    );
	    $model = M ( "yinhang" );
	       if ($model->where ( "id='$id'" )->save ( $data )) {
	            $this->success("修改成功！", U('xitong/yinhang'));
	        } else {
	            $this->error ( "修改失败！" );
	        }

> 2016-5-31 APP2.0
=======================================================
1. tpl_admin/simpleboot/Admin_new/Xitong/version_edit.html
    - 22行 替换<td><textarea rows="2" cols="20" name="extra" class="inputtext" style="height:100px;width:500px;">{$data.extra}</textarea></td>

> 2016-5-25 APP2.0
=======================================================
1. Application/Admin_new/Controller/JiaoyiController.class.php
    - 728行 sql字段修改
2. Application/Weixin/Controller/ScanController.class.php
    - 402-408行 新单推送加判断
3. 数据库修改
    - ALTER TABLE `cw_expend` ADD `user_bank` VARCHAR(128) CHARACTER SET utf8 COLLATE utf8_general_ci NOT NULL COMMENT '开户银行' AFTER `tixian_name`;


> 2016-5-24 APP1.9
=======================================================
* 以下文件增加配置项 define(req_time,'60'); //短信发送间隔控制，单位秒。
    - /var/www/appapi/application/Weixin/Conf
    - /var/www/zndev/application/Weixin/Conf
    - /var/www/wxdev/application/Weixin/Conf
* crontab 增加订单即将超时提醒器
    - */5 * * * * wget -a /var/tmp/appapi-overdue_remind.log -O /var/tmp/appapi-overdue_remind.txt 'http://appapi.xiaoxianlink.com/index.php?g=xiaoxian&m=Xindan&a=overdue_remind'  &>> /var/tmp/appapi-overdue_remind.out'

> 2016-5-6 APP1.4
=======================================================
1. application/Weixin/Controller/ScanController.class.php
    - success_pay()方法替换
2. application/Weixin/Conf/config.php
    - Line 114 增加手续费配置  line 115 增加请求时间配置
4. application/Weixin/Controller/ApiController.class.php
    - finish_order()方法替换

> 2016-4-29 APP1.3
=======================================================
1. application/Weixin/Controller/ScanController.class.php
    - 推送内容配置 line 371-383  409-419
    - Line133-144
10. application/Admin_new/Controller/JiaoyiController.class.php
    - Line728 sql加字段card_number，tixian_name,  line442 sql加字段status
    - line 729-733  736-741  801-805
11. tpl_admin/simpleboot/Admin_new/Jiaoyi/tixian.html
    - Line 108、109  112


>>ALTER TABLE `cw_expend` ADD `card_number` VARCHAR(64) CHARACTER SET utf8COLLATE utf8_general_ci NOT NULL COMMENT '银行卡号' AFTER `expend_sn`;

>>ALTER TABLE `cw_expend` ADD `tixian_name` VARCHAR(32) NOT NULL COMMENT '提现户名' AFTER `card_number`;


> 2016-4-28 APP1.2
=======================================================
1. application/Admin_new/Controller/JiaoyiController.class.php
    - 增加处理人、处理时间和编号、已处理计数修改 Line 677-681 
    - line 685-690     line 749-753   line438
2. tpl_admin/simpleboot/Admin_new/Jiaoyi/tixian.html
    - 模板页面处理人加判断  Line 111
3. application/Xiaoxian/Controller/XindanController.class.php
    - 新单列表接口  倒计时排序 line 35
4. application/Xiaoxian/Controller/JiedanController.class.php
    - 接单列表接口  倒计时排序 line 44
5. application/Xiaoxian/Controller/ShezhiController.class.php
    - gerenzhuangtai() 方法整体替换
    - jiedanKaiguan() 方法整体替换
6. application/Xiaoxian/Controller/SmsController.class.php
    - Line 55-66
7. application/Xiaoxian/Controller/JiedanController.class.php
    - Line 144-156
8. application/Xiaoxian/Controller/UserController.class.php
    - Line 116-121
9. application/Admin_new/Controller/FuwuController.class.php
    - Line 44
10. tpl_admin/simpleboot/Admin_new/Fuwu/fuwu_list.html
    - Line 70、84
11. tpl_admin/simpleboot/Admin_new/Jiaoyi/fuwu.html
    - Line 207 、224
 
> 2016-4-27 APP1.1
=======================================================
1. application/Xiaoxian/Controller/ShezhiController.class.php
    - 设置接单开关状态接口 line:20-59  line 66-80
    - 设置个人状态接口  加账户状态返回
    - 推送内容配置
    -（jiedanKaiguan、gerenzhuangtai 两个接口替换）
2. application/Xiaoxian/Controller/UserController.class.php
    -（login方法替换）
    - 登录接口  改状态初始值，环信用户名使用服务商编码
3. application/Xiaoxian/Controller/XiaoxiController.class.php
    - 消息列表接口、最新消息接口更改消息时间格式 line 43、122、131、140
4. application/Xiaoxian/Controller/XindanController.class.php
    -（整个文件替换）
    - 我来办理、办不了、超时删除接口加账户封存状态的判断
    - 推送内容配置
    - 增加新单6小时过期提醒
5. application/Xiaoxian/Controller/YinlianController.class.php
    - 推送内容配置 line 35-37  109-111
6. application/Admin_new/Controller/FuwuController.class.php
    - 账户封存，接单状态关闭  line 82   推送内容配置 line 627-630
7. application/Weixin/Controller/ScanController.class.php
    - 推送内容配置 line 410-412  377-379
8. application/Weixin/Controller/ApiController.class.php
    - 推送内容配置 line 557-559  612-614
9. application/Weixin/Conf/config.php
    - 增加推送消息配置 line 84-112
 
>> ALTER TABLE `cw_services` CHANGE `grade` `grade` DECIMAL(10,2) NULL DEFAULTNULL COMMENT '评分';
>> ALTER TABLE `cw_services` ADD `status` INT(11) NOT NULL COMMENT '是否接单状态：0是，1否' ;
 
> 2016-4-22 APP1.0
==================================================
* 紫牛：
    1. application/Admin_new/Controller/XitongController.class.php
        -（文件底部添加了银行管理和版本管理 ， 行数：796--结束）
    2. application/Admin_new/Controller/FuwuController.class.php
        -（增加帮助与规则更新提醒消息推送 ，  624--635）
    3. 增加文件
       - tpl_admin/simpleboot/Admin_new/Xitong/yinhang.html
       - tpl_admin/simpleboot/Admin_new/Xitong/yh_add.html
       - tpl_admin/simpleboot/Admin_new/Xitong/yh_edit.html
       - tpl_admin/simpleboot/Admin_new/Xitong/version.html
       - tpl_admin/simpleboot/Admin_new/Xitong/version_add.html
       - tpl_admin/simpleboot/Admin_new/Xitong/version_edit.html
* 小仙：
    4. application/Weixin/Controller/ApiController.class.php
       -（完成订单增加订单完成提醒推送和可提现金额变动提醒推送，    549- -563， 609- -618）
    5. application/Weixin/Controller/ScanController.class.php
       -（微信端支付完成增加新订单推送提醒和账户余额变动提醒  371--383，  409--416）
* 通用：
    6. application/Weixin/Controller/IndexController.class.php
       -（推送方法集成， 1027--结束）
    7. application/Weixin/Conf/config.php
       -（参数配置添加   49--82）
    8. application/Common/getui  个推集成
* SQL语句：

>> ALTER TABLE `cw_message` ADD `order_id` INT(11) NOT NULL COMMENT '订单id' ;

>> CREATE TABLE `os_chewu`.`cw_version` ( `id` INT(11) NOT NULL AUTO_INCREMENT COMMENT '自增长主键' , `url` VARCHAR(128) NOT NULL COMMENT '下载地址' , `version` VARCHAR(16) NOT NULL COMMENT '版本号' , `extra` VARCHAR(256) NOT NULL COMMENT '版本说明' , `is_must` INT(11) NOT NULL COMMENT '是否强制更新，0否 1是' , `update_time` INT(11) NOT NULL COMMENT '更新时间' , PRIMARY KEY (`id`) ) ENGINE = MyISAM COMMENT = '版本更新';