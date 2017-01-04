<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN" 
    "https://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html xmlns="https://www.w3.org/1999/xhtml" 
      xmlns:widget="https://www.netvibes.com/ns/">
    <head>   
        <title>Project Tracking</title>
        <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
        <meta name="debugMode" content="true" />   
        <meta name="apiVersion" content="1.3" />
        <meta name="author" content="PATH Project Team" />
        <meta name="responsible" content="PATH Project Team" />
        <meta name="description" content="PATH Project App" />
        <meta name="version" content="1.0.0" />
        <meta name="audience" content="all" />
        <meta name="category" content="Sales" />
        <meta name="data-type" content="none" />
        <meta name="data-provider" content="none" />
        <meta name="data-business-responsible" content="" />
        <meta name="autoRefresh" content="0" />
        <script type="text/javascript" src="common/js/config.js"></script>
        <script type="text/javascript" src="../UIKIT/UIKIT.js"></script>
        <link rel="stylesheet" type="text/css" href="../UIKIT/UIKIT.css" />
        <link rel="stylesheet" type="text/css" href="common/css/fontFace.css" />
        <style>
            .row{
                margin-bottom: 20px;
                margin-top: 20px;
            }
            .autocomplete{
                width: 45%;
                display : inline-block;
                margin-right: 20px;
            }
        </style>
        <script type="text/javascript">
            //<![CDATA[	
            "use strict";

            var DJN5TestWidget = {
                onLoad: function() {
                    widget.body.empty();
                    
                }
            };

            widget.launchWidget = function() {
                require.config({
                    paths: {
                        PATHP: "https://mywidgetfactory/apps2/PATHProject",
                        jquery: "https://mywidgetfactory/thirdparty/jquery-1.11.1/jquery",
                        jqueryui: "https://mywidgetfactory/thirdparty/jquery-ui-1.11.2/jquery-ui",
                    },
                    waitSeconds: 0
                });

                widget.addEvents({
                    onLoad: function() {
                        require([
                        "PATHP/common/js/DJN5Test",
                        "jquery",
                        "jqueryui"
                    ],function(DJN5Test){
                        DJN5Test.createForm();
                    });
                    }
                });
            }
            //]]>
        </script>
    </head>
    <body>
    </body>
</html>