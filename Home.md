Current logic:
$(".popoverPopupTrigger").on("mouseenter", function() { 
                        $(this).click();
});

$(".popoverPopupTrigger").on("mouseleave", function(e) { 
    if(e.target === $(".popoverPopupTrigger")){
        if (!$(".popover:hover").length) {
            popoverObj.hide();
        }else{
        popoverObj.show();
		}
    }else{
        popoverObj.hide();
    }
});   

$(".popover").on("mouseout", function() { 
    popoverObj.hide();
});
