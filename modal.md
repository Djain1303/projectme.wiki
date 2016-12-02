'detailGridcolModel': [{
                    name: 'name',
                    width: '10%',
                    index: 'name',
                    title: false,
                    resizable: false,
                    sortable: false,
                    formatter: function(cellvalue, options, rowObject) {
                        var cellHtml = "<span class='gridTitle'>" + cellvalue + "</span>";
                        return cellHtml;
                    }
                }, {
                    name: "Status",
                    index: 'Status',
                    width: '5%',
                    title: false,
                    resizable: false,
                    sortable: false,
                    jsonmap: "from[Subtask].to.Status",
                    formatter: function(cellvalue, options, rowObject) {
                        return  pathProjectModel.getStatusMapImage(cellvalue, options, rowObject);
                    }
                }, {
                    name: 'LV0',
                    width: '5%',
                    title: false,
                    resizable: false,
                    sortable: false,
                }, {
                    name: 'LV1',
                    width: '5%',
                    title: false,
                    resizable: false,
                    sortable: false,
                }, {
                    name: 'LV2',
                    width: '5%',
                    title: false,
                    resizable: false,
                    sortable: false,
                }, {
                    name: 'LV3',
                    width: '5%',
                    title: false,
                    resizable: false,
                    sortable: false,
                }, {
                    name: 'LV4',
                    width: '5%',
                    title: false,
                    resizable: false,
                    sortable: false,
                },
                {
                    name: 'attribute[Percent Complete]',
                    index: 'attribute[Percent Complete]',
                    width: '10%',
                    title: false,
                    resizable: false,
                    sortable: false,
                    jsonmap: "attribute[Percent Complete]",
//                    formatter: function(cellvalue, options, rowObject) {
//                        var cellHtml = "<center>" + cellvalue + "</center>";
//                        return cellHtml;
//                    }
                },
                {
                    name: 'Weight',
                    index: 'Weight',
                    width: '10%',
                    title: false,
                    resizable: false,
                    hidden: true,
                    sortable: false,
                    jsonmap: "Weight",
//                    formatter: function(cellvalue, options, rowObject) {
//                        var cellHtml = "<center>" + cellvalue + "</center>";
//                        return cellHtml;
//                    }
                },
                {
                    name: "Win",
                    index: "Win",
                    width: '15%',
                    title: false,
                    resizable: false,
                    sortable: false,
                    jsonmap: "Win",
                    formatter: function(cellvalue, options, rowObject) {

                        var cellHtml = pathProjectModel.multiValuesFormatter(cellvalue, options, rowObject);
                        return cellHtml;
                    }
                }, {
                    name: "Attention",
                    index: "Attention",
                    width: '15%',
                    title: false,
                    resizable: false,
                    sortable: false,
                    formatter: function(cellvalue, options, rowObject) {
                        var cellHtml = pathProjectModel.multiValuesFormatter(cellvalue, options, rowObject);
                        return cellHtml;
                    },
                    jsonmap: "Attention"
                }, {
                    name: 'Escalation',
                    index: 'Escalation',
                    width: '15%',
                    title: false,
                    resizable: false,
                    sortable: false,
                    formatter: function(cellvalue, options, rowObject) {
                        var cellHtml = pathProjectModel.multiValuesFormatter(cellvalue, options, rowObject);
                        return cellHtml;
                    },
                    jsonmap: "Escalation"
                }, {
                    name: 'Comments',
                    index: 'Comments',
                    width: '15%',
                    title: false,
                    resizable: false,
                    sortable: false,
                    formatter: function(cellvalue, options, rowObject) {
                        var cellHtml = pathProjectModel.multiValuesFormatter(cellvalue, options, rowObject);
                        return cellHtml;
                    },
                    jsonmap: "Comments"
                }, {
                    name: 'Next Steps',
                    index: 'Next Steps',
                    width: '15%',
                    title: false,
                    resizable: false,
                    sortable: false,
                    formatter: function(cellvalue, options, rowObject) {
                        var cellHtml = pathProjectModel.multiValuesFormatter(cellvalue, options, rowObject);
                        return cellHtml;
                    },
                    jsonmap: "Next Steps"
                },
            ],