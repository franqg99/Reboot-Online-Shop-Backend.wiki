### Import DB
mongoimport --db reboot-online-shop --collection products --file products.json --jsonArray 

### Update DB
mongoimport --db reboot-online-shop --collection products --drop --file products.json --jsonArray