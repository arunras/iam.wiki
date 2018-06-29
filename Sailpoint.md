# Install Sailpoint
## 1. Start Environment
1. Create installation directory
```
>>> mkdir sailpoint
```
2. Create Directory `identityiq` inside `sailpoint` folder
```
>>>  mkdir identityiq
```
3. Place **identityiq.war** file in `identityiq` folder
```
>>> cp ../identityiq.war identityiq/
```

4. Extract `identityiq.war` 
```
>>> jar -xvf identityiq.war
```
5. Give Read/Write/Execute permission to folder `identityiq`
```
>>> chmod -R 777 identityiq
```
6. Make the IdentityIQ CLI
```
>>> cd ../sailpoint/identityiq/WEB-INF/bin
>>> chmod +x iiq
```










## 2. Configure Extended Searchable Attributes
## 3. Configure the Database
## 4. Import Initialization file in IdentityIQ
## 5. Deploy and Access IdentityIQ HomePage