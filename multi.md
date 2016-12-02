multiValuePopoverCreation: function() {
            var cpElements, j, cppopoverOptions;
            cpElements = widget.getElements('.popoverPopupTrigger');
            for (j = 0; j < cpElements.length; j++) {
                cppopoverOptions = [{
                        trigger: "click",
                        name: cpElements[j].getAttribute("name"),
                        content: cpElements[j].getAttribute("titleattr"),
                        position: "top"
                    }];
                pathApp.getPopover(cppopoverOptions);
            }
        },