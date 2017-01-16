getAjaxData: function(dataOptions, onCompleteCallback, maskObj, onFailureCallback, onTimeoutCallback, onExceptionCallback) {
            var serverMethod = "index";
            if (dataOptions.serverMethod === 'getServerDetails') {
                serverMethod = "getServerDetails";
            }
            var dataCall = {};
            if (maskObj && maskObj.showMask) {
                pathApp.maskWidget(maskObj.element, maskObj.message);
            }
            var args = {
                "serviceMethod": dataOptions.serviceMethod,
                "postData": dataOptions.data,
                "method": dataOptions.method
            },
            params = {
                "args": args
            },
            options = {
                onAPIError: function(error) {
                    LOADINGBAR.end();
                    if (error.code === 408) {
                        options.onTimeout();
                    } else {
                        if (maskObj && maskObj.showMask) {
                            pathApp.unmaskWidget(maskObj.element);
                        }
                        if (onFailureCallback) {
                            onFailureCallback();
                        } else {
                            widget.alertBox.add({
                                className: "warning",
                                message: pathApp.messages.onAPIError
                            });
                        }
                    }
                },
                onTimeout: function() {
                    LOADINGBAR.end();
                    if (maskObj !== undefined && maskObj.showMask) {
                        pathApp.unmaskWidget(maskObj.element);
                    }
                    if (onTimeoutCallback) {
                        onTimeoutCallback();
                    } else {
                        widget.alertBox.add({
                            className: "error",
                            message: pathApp.messages.onTimeout
                        });
                    }
                },
                onException: function(ex) {
                    LOADINGBAR.end();
                    if (maskObj && maskObj.showMask) {
                        pathApp.unmaskWidget(maskObj.element);
                    }
                    if (onExceptionCallback) {
                        onExceptionCallback(ex);
                    } else {
                        widget.alertBox.add({
                            className: "error",
                            message: pathApp.messages.onException
                        });
                    }
                }
            };
            LOADINGBAR.start();
            dataCall = API.call("3DXApp___PathProject", serverMethod, params, function(data) {
                LOADINGBAR.end();
                if (data === null || data.hasOwnProperty("error")) {
                    if (onFailureCallback) {
                        onFailureCallback();
                    } else {
                        widget.alertBox.add({
                            className: "warning",
                            message: pathApp.messages.onAPIError
                        });
                    }
                } else {
                    onCompleteCallback(data);
                }
                if (maskObj && maskObj.showMask) {
                    pathApp.unmaskWidget(maskObj.element);
                }
            }, options);

            return dataCall;
        }