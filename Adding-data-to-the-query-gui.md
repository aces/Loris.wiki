the data_dictionary_builder.php automatically generates the following tables from ip_output.txt
 * parameter_type
 * parameter_type_category
 * parameter_type_category_rel

ip_output.txt is created in step 4

find ../project/instruments/NDB_BVL_Instrument_<TEST_NAME>.class.inc | php quickform_parser.php

cd /var/www/neurodb/tools/
php data_dictionary_builder.php
php quat.php

