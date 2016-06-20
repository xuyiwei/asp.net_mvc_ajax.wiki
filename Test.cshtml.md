<!DOCTYPE html>
<html lang="en-US">

<head>
    <meta charset="UTF-8">
    <title>ueditor demo</title>
    <script language="javascript" type="text/javascript" src="/Skins/default/js/jquery-1.11.1.js"></script>
</head>

<body>
    <script type="text/javascript">

        //这里可以调用自己的保存接口

            function PostString() {
                //openId = "abc";
                $.ajax({
                    url: "/User/SaveOpenId",
                    type: 'POST',
                    data: { msg: "我是 ajax post 过来的消息!" },
                    success:
                        function(obj)
                        {
                            if(obj!="")
                            {
                                alert(obj);
                            }
                            else
                            {
                                alert("失败");
                            }
                        }
                  
                })
            }

            $(document).ready(function () {
                PostString();
            });
    </script>

</body>

</html>