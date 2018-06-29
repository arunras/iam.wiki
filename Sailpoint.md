# Install Sailpoint
## 1. Start Environment
1. Place **identityiq.war** file in installation directory `sailpoint`
```
>>> cp ../identityiq.war .
```
2. Make Directory `identityiq` inside `sailpoint` folder
```
>>>  mkdir identityiq
```
3. Extract `identityiq.war` 
```
>>> jar -xvf identityiq.war
```
4. Give Read/Write/Execute permission to folder `identityiq`
```
>>> chmod -R 777 identityiq
```
4. Make the IdentityIQ CLI
```
>>> cd ../sailpoint/identityiq/WEB-INF/bin
>>> chmod +x iiq
```










## 2. Configure Extended Searchable Attributes
## 3. Configure the Database
## 4. Import Initialization file in IdentityIQ
## 5. Deploy and Access IdentityIQ HomePage