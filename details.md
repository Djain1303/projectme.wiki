define("PATHP/js/view/pathDetailGridView", ['UWA/Class/View', "DS/UIKIT/Input/Button", 'DS/UIKIT/Input/ButtonGroup'], function(View, Button, ButtonGroup) {
    'use strict';
    var gridData, toggleWeightCompletionBtn;
    var toggleGroupingBy = "Stream";
    var toggleValue = "Completion";
    var pathAppDeatilGridView = View.extend(UWA.Class.Debug, {
        tag: 'div',
        template: function(model) {

        },
        /**********************************************************************************************************
        Description : setup() (Name of fucntion) by default this function will get called when view is initialized
        CreatedBy:PRB2 (Owner)
        @param : 
        @return :      
        **********************************************************************************************************/
        setup: function() { //by default this function will get called when view is initialized
            //render the html
            this.render(this.model);
        },
        /*************************************************************************************
        Description : render() (Name of fucntion) calls createGridView() for current context
        CreatedBy:PRB2 (Owner)
        @param : 
        @return :      
        *************************************************************************************/
        render: function() {
            var that = this;
            this.container.empty();
            var backOptions = {
                title: "",
                events: {
                    click: function() {
                        that.options.pathAppJs.backSlideIn("detailMainContainerPATHApp", "homeMainContainerPATHApp");
                        that.options.pathAppJs.manageScrollerToHomeHomePageHeight();
                        toggleGroupingBy = "Stream";
                        toggleValue = "Completion";
                    }
                }
            };
            // that.toggleValue = "Completion";
            // that.toggleGroupingBy = "Stream";
            that.generateHeader(backOptions);
            var options = {
                    "serviceMethod": "TaskList",
                    "method": "POST",
                    "data": {
                        "WidgetData": UWA.Json.encode({
                            "AttrSelectableKey": "listTask",
                            "type": "Task, Gate, Phase",
                            "groupBy": "Domain",
                            "project type": widget.getValue('projectType'),
                            "id": that.options.projectid
                        })
                    }
                },
                maskObj = {
                    "showMask": true,
                    "element": "#gview_idCommonGridTable" + $(that.container).attr("id") + " .ui-jqgrid-bdiv"
                },
                callback = function callback(response) {
                    // $('#projectNameHeaderSpan').text(response["Parent Project"].name);
                    // that.detailResponse = response["Child Projects"];
                    gridData = that.parseTaskListJSONToRequiredFormat(response);
                    $("#idCommonGridTabledetailMainContainerPATHApp")[0].addJSONData(gridData);
                    //Show no record message    
                    if (response.length === 0 || $.isEmptyObject(response)) {
                        $("#idCommonGridTabledetailMainContainerPATHApp").html(that.options.pathAppJs.getNoRecordFoundHTML());
                    }
                };
            that.options.pathAppJs.getAjaxData(options, callback, maskObj);
            that.createGridView();
        },
        /**********************************************************************
        Description : createGridView() (Name of fucntion) creates grid view
        CreatedBy:PRB2 (Owner)
        @param : 
        @return :      
        **********************************************************************/
        createGridView: function() {
            var that = this;
            var gridOptions = {
                datatype: 'local',
                container: that.container,
                width: that.container.getSize().width,
                colModel: (toggleGroupingBy === "Stream") ? that.model.taskColModelStream : that.model.taskColModelLevel,
                colNames: (toggleGroupingBy === "Stream") ? that.model.taskColNamesStream : that.model.taskColNamesLevel,
                shrinkToFit: true,
                pager: false,
                CellSelect: function(rowid, index, contents, event, gridObject) {
                    if (event.target.id === "taskName" + rowid) {
                        console.log(gridData[rowid - 1]["subTask"]);
                        var subTaskData = that.parseSubTaskListJSONToRequiredFormat(gridData[rowid - 1]["subTask"]);
                        console.log(subTaskData);
                    }
                },
                // subGrid: true,
                // subGridOptions: {
                //     plusicon: "ui-icon-carat-1-e",
                //     minusicon: "ui-icon-carat-1-s",
                // },
                /**********************************************************************************************
                Description : subGridRowExpanded() (Name of fucntion) expandes the row and show subgrid
                CreatedBy:PRB2 (Owner)
                @param : subgrid_id : id of the subgrid to be shown, row_id : id of row that has been expanded
                @return :      
                **********************************************************************************************/
                //                 subGridRowExpanded: function(subgrid_id, row_id) {
                //                     var options = {
                //                         "serviceMethod": "TaskList",
                //                         "method": "POST",
                //                         "data": {
                //                             "WidgetData": UWA.Json.encode({
                //                                 "id": row_id,
                //                                 "state": "",
                //                                 "project type": widget.getValue('projectType'),
                //                                 "type": "",
                //                                 "AttrSelectableKey": "listTask"
                //                             })
                //                         }
                //                     },
                //                     callback = function callback(response) {
                //                         var subgrid_table_id;
                //                         subgrid_table_id = subgrid_id + "_t";
                //                         $('[id="' + subgrid_id + '"]').html("<table class='commonSubGridTable' id='" + subgrid_table_id + "'></table>");
                //                         $('[id="' + subgrid_table_id + '"]').jqGrid({
                //                             datatype: "local",
                //                             data: that.parseTaskListJSONToRequiredFormat(response),
                //                             autowidth: true,
                //                             colModel: that.model.hrTaskColModel,
                //                             rowNum:100000,
                //                             colNames: that.model.hrTaskColNames,
                // //                            caption: 'Tasks',
                //                             hidegrid: false,
                //                             height: "auto",
                //                             gridComplete: function() {
                //                                 //Tooltip creation for multivalue columns
                //                                 that.options.pathAppJs.multiValueTooltipCreation();
                //                                 that.setScrollerToTaskList();
                //                             }
                //                         });
                //                         var width = $('[id="' + subgrid_table_id + '"]').jqGrid('getGridParam', 'width');
                //                         if (that.toggleValue === "Weight") {
                //                             $('[id="' + subgrid_table_id + '"]').jqGrid('hideCol', ["%Completion", "%CompletionAvg"]);
                //                             $('[id="' + subgrid_table_id + '"]').jqGrid('showCol', ["%Weight", "%WeightAvg"]);

                //                         } else if (that.toggleValue === "Completion") {
                //                             $('[id="' + subgrid_table_id + '"]').jqGrid('showCol', ["%Completion", "%CompletionAvg"]);
                //                             $('[id="' + subgrid_table_id + '"]').jqGrid('hideCol', ["%Weight", "%WeightAvg"]);
                //                         }

                //                         //Set the grid width after show/hide of columns
                //                         $('[id="' + subgrid_table_id + '"]').jqGrid('setGridWidth', width, true);

                //                         //Show no record message    
                //                         if (response.length === 0 || $.isEmptyObject(response)) {
                //                             $('[id="gview_' + subgrid_table_id + '"]').html(that.options.pathAppJs.getNoRecordFoundHTML());
                //                         }

                //                     };
                //                     that.options.pathAppJs.getAjaxData(options, callback);
                //                 },
                //                 CellSelect: function(rowid) {

                //                 },
                /********************************************************************************************************
                Description : gridComplete() (Name of fucntion) will be called as soon as the grid creation is completed
                CreatedBy:PRB2 (Owner)
                @param :
                @return :      
                ********************************************************************************************************/
                gridComplete: function() {
                    var cpElements, j, cptooltipOptions;
                    cpElements = widget.getElements('.tooltipPopupTrigger');
                    for (j = 0; j < cpElements.length; j++) {
                        cptooltipOptions = [{
                            trigger: "click",
                            name: cpElements[j].getAttribute("name"),
                            content: cpElements[j].getAttribute("titleattr"),
                            position: "top"
                        }];
                        that.options.pathAppJs.getTooltip(cptooltipOptions);
                    }
                },
                /****************************************************************************************************
                Description : loadComplete() (Name of fucntion) will be called as soon as the page load is completed
                CreatedBy:PRB2 (Owner)
                @param :
                @return :      
                ****************************************************************************************************/
                loadComplete: function() {
                    that.setScrollerToTaskList();
                }
            };
            that.options.pathAppJs.createGrid(gridOptions);

        },
        /************************************************************************************
        Description : generateHeader() (Name of fucntion) creates Header for current context
        CreatedBy:PRB2 (Owner)
        @param : backOptions: object
        @return :      
        ************************************************************************************/
        generateHeader: function(backOptions) {
            var that = this,
                src = "";
            var options = {
                    "serviceMethod": "GetImage",
                    "method": "POST",
                    "data": {
                        "WidgetData": UWA.Json.encode({
                            "id": that.options.projectid,
                            "fileFormat": "mxThumbnail Image",
                        })
                    }
                },
                callback = function callback(response) {
                    if (response)
                        src = "data:image/png;base64," + response;
                    else
                        src = "";
                    $('#projectImage').attr("src", src);
                };
            that.options.pathAppJs.getAjaxData(options, callback);

            if (widget.getElement('#headerTitleBar')) {
                widget.getElement('#headerTitleBar').remove();
            }

            var openInEnoviaBtn = new Button({
                value: 'Open in Project Management',
                className: 'primary btnCustom ',
                events: {
                    onClick: function() {
                        var options = {
                                "serverMethod": "getServerDetails"
                            },
                            callback = function callback(response) {
                                var URL = response + "/common/emxNavigator.jsp?isPopup=true&mode=tree&objectId=" + that.options.projectid;
                                window.open(URL, '_blank');
                            };
                        that.options.pathAppJs.getAjaxData(options, callback);

                    }
                }
            });
            UWA.createElement('div', {
                'id': 'headerTitleBar',
                "class": 'bold headerTitleBar row',
                styles: {
                    "margin-top": "1%"
                },
                html: [{
                    "tag": "div",
                    "class": "col-xs-12 col-sm-12",
                    styles: {
                        "padding-left": " 0px"
                    },
                    html: [{
                        "tag": "div",
                        "class": "col-sm-6 col-xs-6",

                        html: [{
                            tag: 'div',
                            //                                        "class": "col-sm-1 col-xs-1",
                            styles: {},
                            html: [{
                                "tag": "div",
                                "class": "backimage",
                                html: [{
                                    'tag': 'span',
                                    'id': 'backClick',
                                    "class": "fonticon fonticon-left-open-big backClickIco",
                                    events: backOptions.events

                                }, {
                                    "tag": "img",
                                    "id": "projectImage",
                                    "src": src,
                                    "alt": "No Image"
                                }]
                            }, {
                                tag: 'div',
                                "class": "title",
                                html: [{
                                        "tag": "div",
                                        "id": "projectNameHeaderSpan",
                                        "text": backOptions.title,
                                        styles: {
                                            "font-size": "20px"
                                        }
                                    }, {
                                        "tag": "div",
                                        "id": "openInEnovia",
                                        "html": openInEnoviaBtn
                                    }

                                ]
                            }]
                        }, ]
                    }, {
                        "tag": "div",
                        "class": "col-sm-6 col-xs-6 toggleButtons",
                        html: [{
                            "tag": "div",
                            styles: {
                                "float": "right",
                            },
                            "html": [{
                                    "tag": "span"
                                },
                                that.getToggleButtonsWeightCompletion()
                            ]
                        }, {
                            "tag": "div",
                            styles: {
                                "float": "right",
                            },
                            "html": [{
                                    "tag": "span",
                                    "text": "View Task by",
                                    styles: {
                                        "margin-right": "5px"
                                    }
                                },
                                that.getToggleGroupingButton()
                            ]
                        }]
                    }, ]
                }],
            }).inject(widget.getElement("#headerContainerPATHApp"));
        },
        /********************************************************************************************************************
        Description : getToggleButtonsDetailPage() (Name of fucntion) creates button group for toggling between weight and completeion
        CreatedBy:PRB2 (Owner)      ModifiedBy:DJN5(owner)
        @param : 
        @return : buttonGroup
        ********************************************************************************************************************/
        getToggleButtonsWeightCompletion: function() {
            var that = this;
            toggleWeightCompletionBtn = new ButtonGroup({
                type: 'radio',
                buttons: [{
                    "value": "Weight",
                    "id": "weightToggleBtn",
                    "name": "Weight",
                }, {
                    "value": "Completion",
                    "id": "completionToggleBtn",
                    "name": "Completion",
                    active: true
                }],
                events: {
                    onClick: function(e, button) {
                        toggleValue = button.options.value;
                        that.toggleWeightCompletion();
                    }
                }
            });
            return toggleWeightCompletionBtn;
        },
        /********************************************************************************************************************
        Description : toggleWeightCompletion() (Name of fucntion) toggles between weight and completion ass par button value
        CreatedBy:DJN5 (Owner)   
        @param : 
        @return : 
        ********************************************************************************************************************/
        toggleWeightCompletion: function() {
            var width = $("#idCommonGridTabledetailMainContainerPATHApp").jqGrid('getGridParam', 'width');
            if (toggleValue === "Weight") {
                $("#idCommonGridTabledetailMainContainerPATHApp").jqGrid('hideCol', ["%Completion", "%CompletionAvg"]);
                $("#idCommonGridTabledetailMainContainerPATHApp").jqGrid('showCol', ["%Weight", "%WeightAvg"]);
            } else if (toggleValue === "Completion") {
                $("#idCommonGridTabledetailMainContainerPATHApp").jqGrid('showCol', ["%Completion", "%CompletionAvg"]);
                $("#idCommonGridTabledetailMainContainerPATHApp").jqGrid('hideCol', ["%Weight", "%WeightAvg"]);
            }
            // get current width
            $("#idCommonGridTabledetailMainContainerPATHApp").jqGrid('setGridWidth', width, true);
            $("#idCommonGridTabledetailMainContainerPATHApp")[0].addJSONData(gridData);
        },
        /********************************************************************************************************************
        Description : getToggleButtonsDetailPage() (Name of fucntion) creates button group for toggling between weight and completeion
        CreatedBy:DJN5(owner)
        @param : 
        @return : buttonGroup
        ********************************************************************************************************************/
        getToggleGroupingButton: function() {
            var that = this;
            return new ButtonGroup({
                type: 'radio',
                buttons: [{
                    "value": "Level",
                    "id": "levelToggleBtn",
                    "name": "Level"
                }, {
                    "value": "Stream",
                    "id": "streamToggleBtn",
                    "name": "Stream",
                    active: true
                }],
                events: {
                    onClick: function(e, button) {
                        toggleGroupingBy = button.options.value;
                        toggleWeightCompletionBtn.setDisabled(true);
                        if (button.options.value === "Stream") {
                            $('#idCommonGridTabledetailMainContainerPATHApp').jqGrid('GridDestroy');
                            var options = {
                                    "serviceMethod": "TaskList",
                                    "method": "POST",
                                    "data": {
                                        "WidgetData": UWA.Json.encode({
                                            "AttrSelectableKey": "listTask",
                                            "type": "Task, Gate, Phase",
                                            "groupBy": "Domain",
                                            "project type": widget.getValue('projectType'),
                                            "id": that.options.projectid
                                        })
                                    }
                                },
                                maskObj = {
                                    "showMask": true,
                                    "element": "#gview_idCommonGridTable" + $(that.container).attr("id") + " .ui-jqgrid-bdiv"
                                },
                                callback = function callback(response) {
                                    // $('#projectNameHeaderSpan').text(response["Parent Project"].name);
                                    // that.detailResponse = response["Child Projects"];
                                    gridData = that.parseTaskListJSONToRequiredFormat(response);
                                    $("#idCommonGridTabledetailMainContainerPATHApp")[0].addJSONData(gridData);
                                    that.toggleWeightCompletion();
                                    //Show no record message    
                                    if (response.length === 0 || $.isEmptyObject(response)) {
                                        $("#idCommonGridTabledetailMainContainerPATHApp").html(that.options.pathAppJs.getNoRecordFoundHTML());
                                    }
                                    toggleWeightCompletionBtn.setDisabled(false);
                                };
                            that.options.pathAppJs.getAjaxData(options, callback, maskObj);
                            that.createGridView();
                        } else if (button.options.value === "Level") {
                            $('#idCommonGridTabledetailMainContainerPATHApp').jqGrid('GridDestroy');
                            var options = {
                                    "serviceMethod": "TaskList",
                                    "method": "POST",
                                    "data": {
                                        "WidgetData": UWA.Json.encode({
                                            "AttrSelectableKey": "listTask",
                                            "type": "Task, Gate, Phase",
                                            "groupBy": "Step",
                                            "project type": widget.getValue('projectType'),
                                            "id": that.options.projectid
                                        })
                                    }
                                },
                                maskObj = {
                                    "showMask": true,
                                    "element": "#gview_idCommonGridTable" + $(that.container).attr("id") + " .ui-jqgrid-bdiv"
                                },
                                callback = function callback(response) {
                                    // $('#projectNameHeaderSpan').text(response["Parent Project"].name);
                                    // that.detailResponse = response["Child Projects"];
                                    gridData = that.parseTaskListJSONToRequiredFormat(response);
                                    $("#idCommonGridTabledetailMainContainerPATHApp")[0].addJSONData(gridData);
                                    that.toggleWeightCompletion();
                                    //Show no record message    
                                    if (response.length === 0 || $.isEmptyObject(response)) {
                                        $("#idCommonGridTabledetailMainContainerPATHApp").html(that.options.pathAppJs.getNoRecordFoundHTML());
                                    }
                                    toggleWeightCompletionBtn.setDisabled(false);
                                };
                            that.options.pathAppJs.getAjaxData(options, callback, maskObj);
                            that.createGridView();
                        }
                    }
                }
            });

        },
        /************************************************************************************
        Description : setScrollerToTaskList() (Name of fucntion) Sets UIKIT scroller to Tasklist Subgrid 
        CreatedBy:DJN5 (Owner)
        @param : 
        @return :     
        ************************************************************************************/
        // setScrollerToTaskList: function() {
        //     var scroll = widget.getElement("#detailMainContainerPATHApp .ui-jqgrid-bdiv");
        //     var containerScrollGrid = widget.getElement("#detailMainContainerPATHApp .ui-jqgrid-view");

        //     new Scroller({
        //        element: scroll
        //     }).inject(containerScrollGrid);
        // },
        // /******************************************************************************************************
        // Description : setScrollerToTaskList() (Name of fucntion) Sets UWA scroller to tasklist container 
        // CreatedBy:DJN5 (Owner)
        // @param : 
        // @return :     
        // ******************************************************************************************************/
        setScrollerToTaskList: function() {
            widget.containerScrollerTaskList = new UWA.Controls.Scroller(widget.getElement('#detailMainContainerPATHApp .ui-jqgrid-bdiv'), {
                scrollableX: false,
                scrollTime: 400,
                scrollSize: 50,
                height: widget.getViewportDimensions().height - 150,
                scrollbar: {
                    autoHide: true,
                    width: 8,
                    draggable: true,
                    bgColor: "#fff",
                    className: "scrollerVisibility"
                },
                events: {
                    onMouseWheel: function() {
                        this.dispatchEvent("onRefresh");
                    },
                    onScrollStart: function() {
                        $(".tooltip").remove();
                        this.dispatchEvent("onRefresh");
                    },
                    onScrollEnd: function() {

                    },
                    onScrollMove: function() {
                        this.dispatchEvent("onRefresh");
                        $(".tooltip").remove();
                    },
                    //Added for tab and shift + tab
                    onKeyDown: function(event) {
                        var that = this,
                            position = that.position,
                            element = UWA.Event.getElement(event),
                            newPosition = {
                                x: position.x,
                                y: position.y
                            },
                            delta = -0.8,
                            scrollSize = that.getScrollSize();
                        if (event.keyCode === 9) {
                            if (event.shiftKey) {
                                delta = 1;
                            }
                            newPosition.y += delta * scrollSize.y;

                            that.scrollToElement(element, newPosition, 100);

                        }
                        this.dispatchEvent("onRefresh");
                        //test sdfsdf

                    }
                }
            });
        },
        /************************************************************************************************************
        Description : parseTaskListJSONToRequiredFormat() (Name of fucntion) parse TaskListJSON to required format
        CreatedBy:PRB2 (Owner) ModifiedBy:DJN5 (Owner)
        @param : response
        @return : 
        ************************************************************************************************************/
        parseTaskListJSONToRequiredFormat: function(response) {
            var data = [];
            var responseObj;
            for (var key in response) {
                if (response.hasOwnProperty(key)) {
                    for (var i = 0; i < response[key]["Task Details"].length; i++) {
                        var attributeRowSpan = (i === 0) ? {
                            rowspan: response[key]["Task Details"].length
                        } : {
                            display: "none"
                        };
                        if (toggleGroupingBy === "Stream") {
                            responseObj = {
                                "Stream": key,
                                "name": response[key]["Task Details"][i].name,
                                attr: {
                                    "Stream": attributeRowSpan,
                                    "%CompletionAvg": attributeRowSpan,
                                    "%WeightAvg": attributeRowSpan
                                },
                                "%CompletionAvg": response[key]["Average Completion"],
                                "%WeightAvg": response[key]["Average Weight"],
                                "Level": response[key]["Task Details"][i]["Step"],
                                "Status": response[key]["Task Details"][i]["Status"],
                                "%Completion": response[key]["Task Details"][i]["attribute[Percent Complete]"],
                                "Reference": response[key]["Task Details"][i]["Reference"],
                                "%Weight": response[key]["Task Details"][i]["Weight"],
                                "Wins": response[key]["Task Details"][i]["Win"],
                                "Attention": response[key]["Task Details"][i]["Attention"],
                                "Escalation": response[key]["Task Details"][i]["Escalation"],
                                "Comments": response[key]["Task Details"][i]["Comments"],
                                "NextSteps": response[key]["Task Details"][i]["Next Steps"],
                                "subTask": response[key]["Task Details"][i]["subTask"]
                            };
                        } else if (toggleGroupingBy === "Level") {
                            responseObj = {
                                "Level": key,
                                "name": response[key]["Task Details"][i].name,
                                attr: {
                                    "Level": attributeRowSpan,
                                    "%CompletionAvg": attributeRowSpan,
                                    "%WeightAvg": attributeRowSpan
                                },
                                "%CompletionAvg": response[key]["Average Completion"],
                                "%WeightAvg": response[key]["Average Weight"],
                                "Stream": response[key]["Task Details"][i]["Domain"],
                                "Status": response[key]["Task Details"][i]["Status"],
                                "%Completion": response[key]["Task Details"][i]["attribute[Percent Complete]"],
                                "Reference": response[key]["Task Details"][i]["Reference"],
                                "%Weight": response[key]["Task Details"][i]["Weight"],
                                "Wins": response[key]["Task Details"][i]["Win"],
                                "Attention": response[key]["Task Details"][i]["Attention"],
                                "Escalation": response[key]["Task Details"][i]["Escalation"],
                                "Comments": response[key]["Task Details"][i]["Comments"],
                                "NextSteps": response[key]["Task Details"][i]["Next Steps"],
                                "subTask": response[key]["Task Details"][i]["subTask"]
                            };
                        }
                        data.push(responseObj);
                    }
                }
            }
            // $("#idCommonGridTabledetailMainContainerPATHApp").jqGrid('setGridParam', {data: data}).trigger('reloadGrid');
            return data;
        },
        parseSubTaskListJSONToRequiredFormat: function(response) {
            var that = this;
            var data = [];

            var key = that.toggleValue === "Weight" ? "weight" : "completion"
            if (Array.isArray(response)) {
                for (var i = 0; i < response.length; i++) {
                    var responseObj = {
                        id: response[i]["id"],
                        "name": response[i]["name"],
                        "Level": response[i]["Step"],
                        "Status": response[i]["Status"],
                        "attribute[Percent Complete]": response[i]["attribute[Percent Complete]"],
                        "Weight": response[i]["Weight"],
                        "Reference": response[i]["Reference"],
                        "Win": response[i]["Win"],
                        "Attention": response[i]["Attention"],
                        "Escalation": response[i]["Escalation"],
                        "Comments": response[i]["Comments"],
                        "Next Steps": response[i]["Next Steps"]
                    };
                    data.push(responseObj);
                }
            }
            return data;
            //            $("#idCommonGridTabledetailMainContainerPATHApp").jqGrid('setGridParam', {data: data}).trigger('reloadGrid');
        }
    });
    return {
        pathAppGridView: pathAppDeatilGridView
    };
});