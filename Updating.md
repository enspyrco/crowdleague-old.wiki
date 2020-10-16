

### Re-generate platform code 

- [ ] delete `ios` and `android` folders 
- [ ] run `flutter create .` 
- [ ] run scripts to replace changes we still want 
   - [ ] `./.scripts/get-credentials.sh` 
   - [ ] see #172 
   - [ ] see #173 
- [ ] go through git changes and replace anything we still want 
- [ ] add the `GoogleServices.info` to `Runner/Runner` in XCode 
- [ ] add capabilities in XCode (eg. Sign in with Apple) 
- [ ] test build and run on ios and android 