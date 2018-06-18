Welcome to the fuse_shift wiki!

### Basic Registration Process:
1. Contact Person types in registrations. They get a success view with the data.
2. Contact Person and registered person get an email with the data. Registered person gets a confirm link. Contact person gets an edit link.
3. data is saved encrypted (and can also be decrypted with fuse_shift_tools on magicjascha profile)

### Main identifier of a registration
... is the email or more precisely the hashed_email, since the email is encrypted in a way that's temporally changing (= the encryption doesn't reproduce the same result each time, but the hashed_email does) 

### Edit Process
1. Contact Person can edit the data via email link pointing towards the main identifier hashed_email.
2. Only the filled out fields in the form will overwrite the corresponding former content. The other database column content stays as before.
3. Contact Person and registered person get an email with the changed data (only the fresh one, since the old one is encrypted and not accessible anymore).

### How we check and save the input registration data 
-> Look at app/controllers/registrations_controller.rb
Both in update and create we create two instances of class Registration:
1. The first one is the normal input data, which is validated, but not saved.
2. The second one is the encrypted data, which is saved, but not validated.

#### What should be encrypted?
Everything, except...
- the hashed_email column. Actually it is already another kind of encryption. We need it for reidentifying registrations.
- the confirmed column. We need it to check, if a registration is confirmed (= email-adress is correct, and registered person is responding).

### Easy text changing for admins
All user visible texts (emails, views,...) should be in config/locales/en.yml 