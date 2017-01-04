define(['UWA/Controls/Scroller', 'DS/UIKIT/Autocomplete'], function (ScrollerObj, Autocomplete) {
    var DJN5Widget = {
        createForm: function(){
            widget.body.empty();
            //DataSets
            var movieDataset = {
                'name' : 'Movies',
                'items': [
                    { value : 'Usual Suspects' },
                    { value : 'Fight Club'},
                    { value : 'Dragonball Evolution'}
                ]
            }

            var stateDataset = {
                'items': [
                    {
                        value : 'Rajasthan',
                        'cities' : {'items': [
                            {value : 'Jaipur'},
                            {value : 'Kota'},
                            {value : 'Udaipur'}
                        ]}
                    },
                    { 
                        value : 'Maharashtra',
                        'cities' : {'items' : [
                            {value : 'Mumbai'},
                            {value : 'Pune'},
                            {value : 'Nagpur'}
                        ]}
                    },
                    { 
                        value : 'Karnataka',
                        'cities' : {'items' : [
                            {value : 'Bangalore'},
                            {value : 'Mysore'}
                        ]}
                    }
                ]
            }
            $.getJSON('DJN5Test.json', function(data){
                window.alert(data);
            });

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
                placeholder: 'Choose a movie...',
                events: {
                    //isEmpty validation
                    onBlur: function() {
                        if (autocompleteMovie.isEmpty()) {
                            window.alert("Autocomplete can't be empty");
                        }
                    }
                }
            });

            autocompleteMovie.addDataset(movieDataset);
            autocompleteMovie.inject(rowElement);

            // Dependent Autocompletes
            rowElement = UWA.createElement('div', {
                'class': 'row'
            }).inject(formContainer);

            var autocompleteState = new Autocomplete({
                showSuggestsOnFocus: true,
                placeholder: 'Choose a State...',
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
                placeholder: 'Choose a City...',
                multiSelect: true
            });

            autocompleteState.addDataset(stateDataset);
            autocompleteState.inject(rowElement);
            autocompleteCity.inject(rowElement);
        }
    }
    return DJN5Widget;
});