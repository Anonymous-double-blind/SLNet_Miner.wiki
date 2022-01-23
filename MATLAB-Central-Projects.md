# Checking if MATLAB Central projects allow redistribution

In MatLab central, all user submitted projects will be assigned a default BSD license according to their [FAQ](https://www.mathworks.com/matlabcentral/FX_transition_faq.html). 

Hence we can leverage the text in the BSD license to check if any particular project allow redistribution or not. 

The following query list projects which does not have BSD license:

`select * from matc_projects where REPLACE(license, CHAR(10), ' ') not like '%Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met%'`


CHAR(10)is new line.