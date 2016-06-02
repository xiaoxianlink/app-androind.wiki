> file:Application/Admin_new/Controller/XitongController.class.php

> yhedit_post()方法替换 2016-06-01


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
