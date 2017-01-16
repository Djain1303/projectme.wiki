define(["UWA/Core",'UWA/Controls/Scroller', 'DS/UIKIT/Autocomplete', 'DS/UIKIT/Input/Button', 'DS/UIKIT/Spinner'], function (UWACore, ScrollerObj, Autocomplete, Button, Spinner) {
    var DJN5Widget = {
        createForm: function(){
            widget.body.empty();

            // fetching datasets for autocompletes
            var stateDataset, movieDataset;
            require(["PATHP/common/js/DJN5TestStateDataset"], function(stateObj){
                    stateDataset = stateObj;
                    autocompleteState.addDataset(stateDataset);
            });
            
            // UWA.Data.getJson("https://widgetfactorydev.extranet.3ds.com/apps2/PATHProject/common/js/movieDatasetDJN5.json", function(data){
            //     movieDataset =  data;
            //     autocompleteMovie.addDataset(movieDataset);
            // });
            // getAjaxData: function(onCompleteCallback) {
            //     spinner.show();
            //     dataCall = UWA.Data.getJson("https://widgetfactorydev.extranet.3ds.com/apps2/PATHProject/common/js/movieDatasetDJN5.json", function(data){
            //         spinner.hide();
            //         if (data === null){

            //         }else{
            //             onCompleteCallback(data);
            //         }
            //     }, options);
            //     return dataCall
            // }

            // $.getJSON("https://mywidgetfactory/apps2/PATHProject/common/js/DJN5TestMovieDataset.json", function(data){
            //     movie = data;
            //     console.log(movie);
            // });

            var formContainer = UWA.createElement('div', {
                'id': 'formPreview',
                'class': 'container-fluid'
            }).inject(widget.body);

            // Single Select Autocomplete
            rowElement = UWA.createElement('div', {
                'class': 'row'
            }).inject(formContainer);

            var autocompleteMovie = new Autocomplete({
                showSuggestsOnFocus: true,
                placeholder: 'Type a movie name for Suggestions',
                minLengthBeforeSearch : 1,
                showSuggestsOnFocus : false,
                allowFreeInput : true,
                noResultsMessage : "",
                events: {
                    // Spinner and datacall
                    onKeyUp: function() {
                        spinner.show();
                        if(autocompleteMovie.datasets.length){
                            autocompleteMovie.datasets.splice(0, autocompleteMovie.datasets.length);
                        }
                        setTimeout(function(){
                            UWA.Data.getJson("https://widgetfactorydev.extranet.3ds.com/apps2/PATHProject/common/js/movieDatasetDJN5.json", function(data){
                                //widget.getElement(".autocomplete-suggests >ul").empty();
                                
                                movieDataset =  data;
                                spinner.hide();
                                autocompleteMovie.addDataset(movieDataset);
                            });
                        }, 3000);
                    }
                }
            });
            
            autocompleteMovie.inject(rowElement);

            var itemSpinner = UWA.createElement('li', {
                "class": 'message'
            });
            itemSpinner.inject(widget.getElement(".autocomplete-suggests"), 'top');
            var spinner = new Spinner();
            spinner.inject(itemSpinner);

            // Dependent Autocompletes
            rowElement = UWA.createElement('div', {
                'class': 'row'
            }).inject(formContainer);

            var autocompleteState = new Autocomplete({
                showSuggestsOnFocus: true,
                placeholder: 'Choose States...',
                multiSelect: true,
                events: {
                    //populate city autocomplete with corresponding dataset
                    onSelect: function(items) {
                        cityDataset = items.cities;
                        autocompleteCity.addDataset(cityDataset);
                    },
                    //remove cities from city dataset corresponding to unselected State
                    onUnselect: function(items){                       
                        removeCity = items.cities.items;
                        for(i=0; i < removeCity.length; i++){
                            for(j =0; j < autocompleteCity.selectedItems.length; j++){
                                if(removeCity[i].value === autocompleteCity.selectedItems[j].value){
                                    autocompleteCity.toggleSelect(autocompleteCity.selectedItems[j]);
                                }
                            }
                        }
                        for(i=0; i < autocompleteCity.datasets.length; i++){
                            if(removeCity[0].value === autocompleteCity.datasets[i].items[0].value){
                                autocompleteCity.datasets.splice(i, 1);
                            }
                        }
                    }
                }
            });
            var autocompleteCity = new Autocomplete({
                showSuggestsOnFocus: true,
                placeholder: 'Choose Cities...',
                multiSelect: true
            });

            autocompleteState.inject(rowElement);
            autocompleteCity.inject(rowElement);


            //Button
            rowElement = UWA.createElement('div', {
                'class': 'row'
            }).inject(formContainer);

            var submitButton = new Button({ 
                value: 'Submit', 
                className: 'primary',
                events:{
                    //isEmpty validation
                    onClick: function() {
                        if (autocompleteMovie.isEmpty()) {
                            window.alert("please select a movie");
                        }
                    }
                }

            });

            submitButton.inject(rowElement);
        }
    }
    return DJN5Widget;
});