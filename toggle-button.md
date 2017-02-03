getToggleButtonsHomePage: function() {
            var that = this;
            return  new ButtonGroup({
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
                        that.toggleValue = button.options.value;
                        var width = $("#idCommonGridTabledetailMainContainerPATHApp").jqGrid('getGridParam', 'width');
                        if (button.options.value === "Weight") {
                            $("#idCommonGridTabledetailMainContainerPATHApp").jqGrid('hideCol', ["attribute[Percent Complete]"]);
                            $("#idCommonGridTabledetailMainContainerPATHApp").jqGrid('showCol', ["Weight"]);
                        } else if (button.options.value === "Completion") {
                            $("#idCommonGridTabledetailMainContainerPATHApp").jqGrid('showCol', ["attribute[Percent Complete]"]);
                            $("#idCommonGridTabledetailMainContainerPATHApp").jqGrid('hideCol', ["Weight"]);
                        }
                        // get current width
                        $("#idCommonGridTabledetailMainContainerPATHApp").jqGrid('setGridWidth', width, true);
                        $("#idCommonGridTabledetailMainContainerPATHApp")[0].addJSONData(gridData);
                        // that.parseTaskListJSONToRequiredFormat();
                    }
                }
            });

        },