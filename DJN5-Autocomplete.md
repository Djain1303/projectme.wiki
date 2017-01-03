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
                        cities : [
                            {value : 'Jaipur'},
                            {value : 'Kota'},
                            {value : 'Udaipur'}
                        ]
                    },
                    { 
                        value : 'Maharashtra',
                        cities : [
                            {value : 'Mumbai'},
                            {value : 'Pune'},
                            {value : 'Nagpur'}
                        ]
                    },
                    { 
                        value : 'Karnataka',
                        cities : [
                            {value : 'Mumbai'},
                            {value : 'Pune'},
                            {value : 'Nagpur'}
                        ]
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

            var autocompleteState = new Autocomplete({
                showSuggestsOnFocus: true,
                placeholder: 'Choose a State...',
                multiSelect: true,
                events: {
                    onSelect: function() {
                        window.alert(autocompleteState.getName());
                    }
                }
            });
            // var autocompleteCity = new Autocomplete({
            //     showSuggestsOnFocus: true,
            //     placeholder: 'Choose a City...',
            //     multiSelect: true
            // });

            autocompleteState.addDataset(stateDataset);
            // autocompleteCity.addDataset(cityDataset);
            autocompleteState.inject(rowElement);
        }
    }
    return DJN5Widget;
});