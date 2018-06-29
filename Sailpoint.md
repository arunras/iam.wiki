# Install Sailpoint
## 1. Start Environment
1. Create installation directory `sailpoint`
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
>>> cd identityiq/WEB-INF/bin
>>> chmod +x iiq
```

## 2. Configure Extended Searchable Attributes
**Configure the Hibernate XML file to add indexed extended attributes**

**1. Edit file IdentityExtended.hbm.xml**
```
>>> vi WEB-INF/classes/sailpoint/object/IdentityExtended.hbm.xml
```

**Copy**
```XML
<property name="middlename" type="string" length="450" access="sailpoint.persistence.ExtendedPropertyAccessor" index="spt_identity_middlename_ci"/>
<property name="city" type="string" length="450" access="sailpoint.persistence.ExtendedPropertyAccessor" index="spt_identity_city_ci"/>
<property name="state" type="string" length="450" access="sailpoint.persistence.ExtendedPropertyAccessor" index="spt_identity_state_ci"/>
<property name="country" type="string" length="450" access="sailpoint.persistence.ExtendedPropertyAccessor" index="spt_identity_country_ci"/>
<property name="department" type="string" length="450" access="sailpoint.persistence.ExtendedPropertyAccessor" index="spt_identity_department_ci"/>
<property name="org" type="string" length="450" access="sailpoint.persistence.ExtendedPropertyAccessor" index="spt_identity_org_ci"/>
<property name="designation" type="string" length="450" access="sailpoint.persistence.ExtendedPropertyAccessor" index="spt_identity_designation_ci"/>
<property name="gender" type="string" length="450" access="sailpoint.persistence.ExtendedPropertyAccessor" index="spt_identity_gender_ci"/>
```

**Add to below**
```XML
<property name="extended5" type="string" length="450" index="spt_identity_extended5_ci"/>
<
.
. Paste
.
>
```

**2. Edit file ApplicationExtended.hbm.xml**
```
>>> vi WEB-INF/classes/sailpoint/object/ApplicationExtended.hbm.xml
```

**Copy**
```XML
<property name="appId" type="string" length="450"
index="spt_app_appId_ci" access="sailpoint.persistence.ExtendedPropertyAccessor"/>
```
**Add to below**
```XML
<property name="extended1" type="string" length="450" index="spt_app_extended1_ci"/>
<...
.
. Paste
.
...>

```

**Generate database schema**
```
>>> cd WEB-INF/bin/
>>> ./iiq schema
```

## 3. Configure the Database
1. Open MySql path
```
>>> cd /usr/local/opt/mysql/bin
```
2. Start MySql Server
```
>>> mysql.server start
```
3. Login to MySQL Client
```
>>> mysql -u root -p
Enter password: root
```
4. Show databases
```
mysql> show databases;
```
5. Load MySQL Schema to create IdentityIQ database
```
mysql> source ../identityiq/WEB-INF/database/create_identityiq_tables.mysql;
```
6. Use IdentityIQ Database
```
mysql> use identityiq;
```
7. Check the description of tables;
```
mysql> describe spt_identity;
```
8. To close MySQL
```
mysql> quite;
```

9. The Configuration of IdentityIQ that uses to connect to the database
A. The configuration file for the IdentityIQ database
```
>>> identityiq/WEB-INF/classes/iiq.properties
```

## 4. Import Initialization file in IdentityIQ
1. Go to path WEB-INF/bin
```
>>> ./iiq console -j
```
2. Import `init.xml` file using JLine
```
> import init.xml
```
3. Quit JLine
```
> quit
```

## 5. Deploy and Access IdentityIQ HomePage
1. Build `identityiq.war`
```
>>> jar -cvf identityiq.war *
```
2. Copy `identityiq.war` to place in tomcat webapps
```
>>> cp indentityiq.war /usr/local/opt/tomcat/libexec/webapps
```
3. Start Tomcat Server
```
>>> ./catalina start
```
4. Goto http://localhost:8080
5. Manage App
```
>> /identityiq start
```
6. Goto http://localhost:8080/identityiq/
```
User: spadmin
Pass: admin
```
