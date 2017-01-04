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

            var city, cityDataset;
            var autocompleteState = new Autocomplete({
                showSuggestsOnFocus: true,
                placeholder: 'Choose a State...',
                multiSelect: true,
                events: {
                    onSelect: function(items) {
                        city = items.cities;
                        cityDataset = JSON.stringify(city);
                        // window.alert(city);
                        window.alert(cityDataset);
                    }
                }
            });
            window.alert(cityDataset);
            var autocompleteCity = new Autocomplete({
                showSuggestsOnFocus: true,
                placeholder: 'Choose a City...',
                multiSelect: true
            });

            autocompleteState.addDataset(stateDataset);
            autocompleteCity.addDataset(cityDataset);
            autocompleteState.inject(rowElement);
            autocompleteCity.inject(rowElement);
        }
    }
    return DJN5Widget;
});