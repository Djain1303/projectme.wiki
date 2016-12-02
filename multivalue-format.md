multiValuesFormatter: function(cellvalue, options) {
                var title = "",
                        i, latestValueFromArray,
                        popoverHtml = "";
                if (Array.isArray(cellvalue)) {
                    if (cellvalue.length > 0) {
                        latestValueFromArray =cellvalue[0];
                        for (i = 0; i < cellvalue.length; i++) {
                            if (title !== "") {
                                title = title + "," + cellvalue[i];
                                popoverHtml = popoverHtml + ", <br> " + cellvalue[i];
                            }
                            else {
                                title = title + cellvalue[i];
                                popoverHtml = popoverHtml + cellvalue[i];
                            }
                                
                        }
                        
                    }
                } else {
                    title = cellvalue;
                    popoverHtml = title;
                    latestValueFromArray=cellvalue;
                }

                
                return UWA.createElement("div", {
                    html: [{
                            "tag": "div",
                            "html": latestValueFromArray,
                            "titleattr": popoverHtml,
                            "class": "popoverPopupTrigger cursorPointer multilineEllipsis",
                            "name": options.gid + options.colModel.name + options.rowId,
                            "id": options.gid + options.colModel.name + options.rowId
                        }]
                }).getHTML();
            },