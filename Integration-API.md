RT User (Contact) Get

URL: https://rtdev-libertyinnorthkorea.cs42.force.com/services/apexrest/rescueteams/contact?id=00356000003EbIO

```JSON

{  
   "status":"OK",
   "contact":{  
      "attributes":{  
         "type":"Contact",
         "url":"/services/data/v36.0/sobjects/Contact/00356000003EbIOAA0"
      },
      "Id":"00356000003EbIOAA0",
      "FirstName":"Jason",
      "LastName":"Swenski",
      "Preferred_Name__c":"Jason",
      "Email":"jason@funraise.io",
      "Birthdate":"1985-12-28",
      "Ethnicity__c":"White",
      "RT_Site_Active__c":true,
      "RT_Site_ID__c":"123",
      "Graduation_Date__c":"2008-12-18",
      "Skype_ID__c":"jswenski",
      "Phone":"(555) 555-5555",
      "Facebook_URL__c":"https://www.facebook.com/public/Jason-Swenski",
      "MailingStreet":"32583 Carmel Way",
      "MailingCity":"Union City",
      "MailingState":"CA",
      "MailingPostalCode":"94587",
      "MailingCountry":"USA"
   }
}


```

RT User (Contact) Create/Update

URL: https://rtdev-libertyinnorthkorea.cs42.force.com/services/apexrest/rescueteams/contact

```json
{  
   "FirstName":"Jason",
   "LastName":"Swenski",
   "Preferred_Name__c":"Jason",
   "Email":"jason@example.com",
   "Birthdate":"1985-12-28",
   "Ethnicity__c":"White",
   "Graduation_Date__c":"2008-12-18",
   "npe01__AlternateEmail__c":"other@example.com",
   "Phone":"5555555555",
   "Skype_Id__c":"jswenski",
   "OtherStreet":"22222 E Some Street",
   "OtherCity":"Some City",
   "OtherState":"CA",
   "OtherPostalCode":"80018",
   "OtherCountry":"USA",
   "MailingStreet":"22222 E Some Street",
   "MailingCity":"Some City",
   "MailingState":"CA",
   "MailingPostalCode":"80018",
   "MailingCountry":"USA",
   "Facebook_URL__c":"https://www.facebook.com/public/Jason-Swenski",
   "Preferred_Contact_Method__c":"{Phone, Email, Text, Video Call, FB Message, Direct Mail}",
   "LeadSource":"{Online Research, Facebook, Other Rescue Team, Tour Event, Book, Other}",
   "RT_Site_ID__c":"RT User Model Primary Key",
   "RT_Site_Active__c":"true/false"
}
```

RT Team (Account) GET

https://rtdev-libertyinnorthkorea.cs42.force.com/services/apexrest/rescueteams/account?id=00156000003o1vJAAQ

``` JSON

{  
   "status":"OK",
   "account":{  
      "attributes":{  
         "type":"Account",
         "url":"/services/data/v36.0/sobjects/Account/00156000003o1vJAAQ"
      },
      "Id":"00156000003o1vJAAQ",
      "Name":"Some Rescue Team",
      "Date_Established__c":"2016-02-01",
      "Rescue_Team_Status__c":"Pending",
      "ShippingCity":"Torrance",
      "ShippingState":"California",
      "ShippingCountry":"United States",
      "Website":"https://funraise.io",
      "Type":"Place of Worship",
      "RT_Site_ID__c":"1"
   }
}


```

https://rtdev-libertyinnorthkorea.cs42.force.com/services/apexrest/rescueteams/account

RT Team (Account) PUT/POST
``` JSON

{  
   "Name":"name",
   "Preferred_Name__c":"preferredname",
   "Date_Established__c":"dateestablished",
   "Date_Inactive__c":"dateinactive",
   "Rescue_Team_Status__c":"rescueteamstatus",
   "ShippingCity":"shippingcity",
   "ShippingState":"shippingstate",
   "ShippingCountry":"shippingcountry",
   "RT_Profile_URL__c":"rtprofileurl",
   "Facebook__c":"facebook",
   "Facebook_Group__c":"facebookgroup",
   "Twitter__c":"twitter",
   "Instagram__c":"instagram",
   "Website":"website",
   "How_Started__c":"howstarted",
   "Type":"type",
   "RT_Site_ID__c":"rtsiteid"
}

```


RT Team Member (Affiliation) GET

https://rtdev-libertyinnorthkorea.cs42.force.com/services/apexrest/rescueteams/affiliation?id=a0C56000000WH3K

```JSON

{  
   "status":"OK",
   "affiliation":{  
      "attributes":{  
         "type":"npe5__Affiliation__c",
         "url":"/services/data/v36.0/sobjects/npe5__Affiliation__c/a0C56000000WH3KEAW"
      },
      "Id":"a0C56000000WH3KEAW",
      "npe5__StartDate__c":"2016-01-14",
      "npe5__Status__c":"Current",
      "Rescue_Team_Role__c":"President",
      "npe5__Contact__c":"00356000003EbIOAA0",
      "npe5__Organization__c":"00156000003o1vJAAQ",
      "npe5__EndDate__c":"2016-02-01",
      "Title__c":"Supreme Leader",
      "RT_Site_ID__c":"1"
   }
}

```


RT Team Member (Affiliation) POST/PUT

https://rtdev-libertyinnorthkorea.cs42.force.com/services/apexrest/rescueteams/affiliation

```JSON

{  
   
  "Id":"a0C56000000WH3KEAW",
  "npe5__StartDate__c":"2016-01-14",
  "npe5__Status__c":"Current",
  "Rescue_Team_Role__c":"President",
  "npe5__Contact__c":"00356000003EbIOAA0",
  "npe5__Organization__c":"00156000003o1vJAAQ",
  "npe5__EndDate__c":"2016-02-01",
  "Title__c":"Supreme Leader",
  "RT_Site_ID__c":"1"
   
}

```