getPopover: function(popoverOptions) {
            popoverOptions.forEach(function(value, key) {
                if (value.content !== "") {
                    var popoverObj = new Popover({
                        trigger: value.trigger === undefined ? "click" : value.trigger,
                        target: value.name === undefined ? "" : widget.getElement('[name="' + value.name + '"]'),
                        body: value.content === undefined ? "" : value.content,
                        events: {
                            onShow: function() {
                                $($(".popover-body")[0]).css({
                                        "word-wrap":"break-word"
                                    });
                                if (value.trigger === "click" && $($(".popover-body")[0]).height() > 150) {
                                    $($(".popover-body")[0]).css({
                                        "height": "150px",
                                        "overflow-y": "scroll",
                                        "overflow-x": "hidden"
                                    });
                                    //this.hide();
                                    this.show();
                                }
                            }
                            
                        },
                        closeOnClick: true,
                        position: value.position === undefined ? "top" : value.position,
                        delay: value.delay === undefined ? {
                            show: 400
                        } : {
                            show: value.delay
                        }
                    });
                    //popver to be trigger on hover over .popoverPopupTrigger class objects
                    $(".popoverPopupTrigger").on("mouseenter", function() { 
                        $(this).click();
                    });
                    //popover should be visible on hover over itself else hide
//                    $(".popoverPopupTrigger").on("mouseleave", function(e) { 
//                        if(e.target === $(".popoverPopupTrigger")){
//                            if (!$(".popover:hover").length) {
//                                popoverObj.hide();
//                            }else{
//                                popoverObj.show();
//                            }
//                        }else{
//                            popoverObj.hide();
//                        }
//                    });  
                    //popver to be hide as soon as mouse leaves popover
                    $(".popover").on("mouseout", function() { 
                        popoverObj.hide();
                    });
                    
                    $(window.parent.document).mouseup(function(e) {
                        var menuDiv = $(".popover");
                        // if the target of the click isn't the container... nor a descendant of the container
                        if (!menuDiv.is(e.target) && menuDiv.has(e.target).length === 0) {
                            popoverObj.hide();
                        }
                    });
                    $(document).mouseup(function(e) {
                        var menuDiv = $(".popover");
                        // if the target of the click isn't the container... nor a descendant of the container
                        if (!menuDiv.is(e.target) && menuDiv.has(e.target).length === 0) {
                            popoverObj.hide();
                        }
                    });
                }
            });
        },