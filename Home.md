Welcome to the fuse_shift wiki!

### Login 
1. http-authentication
2. Contact Person has to register their email-adress (without password)/if they were there before login with this emailadress
3. Contact person has to confirm their email-adress if registered the first time.

### Basic Registration Process:
1. Contact Person clicks 'New Registration'
2. Contact Person submits data.
3. Contact Person and registered person get an email with the data. Registered person gets a confirm link. Contact person gets an edit link.
4. data is saved encrypted asymmetrically in the database (and can also be decrypted with fuse_shift_tools on magicjascha profile
5. Success-Flash-Message and Redirect to Edit. Fields in Edit are auto-filled with client-side-saved registration-data.

### Main identifier of a registration
... is the email or more precisely the hashed_email

### Edit Process
1. Contact Person can edit the data via email link pointing towards the main identifier hashed_email.
2. Only the filled out fields in the form will overwrite the corresponding former content. The other database column content stays as before.
3. The Contact Person gets an email with the changed data (only the fresh one, since the old one is encrypted and not accessible anymore). The registered person gets an email if the email-address was not deleted in the client-side storage. 

### How we check and save the input registration data 
-> Look at app/controllers/registrations_controller.rb
Both in update and create we create two instances of class Registration:
1. @registration has the normal input data, which is validated, but not saved.
2. @registration_saved has the encrypted data, which is saved, but not validated.

#### What is encrypted?
###In the registration database 
... everything is encrypted asymmetrically, except...
- the hashed_email column. Actually it is already another kind of encryption. We need it for reidentifying registrations.
- the confirmed column. We need it to check, if a registration is confirmed (= email-adress is correct, and registered person is responding).

###In the contact_person database

###client_side

### Easy text changing for admins
All user visible texts (emails, views,...) should be in config/locales/en.yml 