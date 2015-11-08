he .modal-backdrop class has z-index set to 1040 and the navbar-fixed-top has z-index set to 1030. Hence, the backdrop displays over the form.

Override the .modal-backdrop z-index value in your CSS file by setting it to a value that is less than the navbar z-index. This will resolve the issue.

in your example navbar navbar-fixed-top need z-index > 1040