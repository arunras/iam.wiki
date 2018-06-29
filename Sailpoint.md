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
1. Configure the Hibernate XML file to add indexed extended attributes

**Edit file**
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



## 3. Configure the Database
## 4. Import Initialization file in IdentityIQ
## 5. Deploy and Access IdentityIQ HomePage