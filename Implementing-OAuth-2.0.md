## Easy Option: Using GTMOAuth2

**Add [GTMOAuth2](https://code.google.com/p/gtm-oauth2/) to your project.***

Only the following files are required:
 - GTMHTTPFetcher.[hm]
 - GTMHTTPFetchHistory.[hm]
 - GTMOAuth2Authentication.[hm]
 - GTMOAuth2SignIn.[hm]
 - GTMOAuth2WindowController.[hm]
 - GTMOAuth2Window.xib

Make sure to comply with the license.

**Here's an example of how to use it**

```objc
- (void) startOAuth2
{
    GTMOAuth2Authentication * auth = [GTMOAuth2WindowController authForGoogleFromKeychainForName:KEYCHAIN_ITEM_NAME
                                                                                        clientID:CLIENT_ID
                                                                                    clientSecret:CLIENT_SECRET];
    
    if ([auth refreshToken] == nil) {
        GTMOAuth2WindowController *windowController =
            [[GTMOAuth2WindowController alloc] initWithScope:@"https://mail.google.com/"
                                            clientID:CLIENT_ID
                                        clientSecret:CLIENT_SECRET
                                    keychainItemName:KEYCHAIN_ITEM_NAME
                                      resourceBundle:[NSBundle bundleForClass:[GTMOAuth2WindowController class]]];
        [windowController autorelease];
        [windowController signInSheetModalForWindow:nil
                                           delegate:self
                                   finishedSelector:@selector(windowController:finishedWithAuth:error:)];
    }
    else {
        [auth beginTokenFetchWithDelegate:self
                        didFinishSelector:@selector(auth:finishedRefreshWithFetcher:error:)];
    }
}

- (void)auth:(GTMOAuth2Authentication *)auth
finishedRefreshWithFetcher:(GTMHTTPFetcher *)fetcher
       error:(NSError *)error {
    [self windowController:nil finishedWithAuth:auth error:error];
}

- (void)windowController:(GTMOAuth2WindowController *)viewController
        finishedWithAuth:(GTMOAuth2Authentication *)auth
                   error:(NSError *)error
{
    if (error != nil) {
        // Authentication failed
        return
    }

    NSString * email = [auth userEmail];
    NSString * accessToken = [auth accessToken];

    MCOIMAPSession * imapSession = [[MCOIMAPSession alloc] init];
    [imapSession setAuthType:MCOAuthTypeXOAuth2];
    [imapSession setOAuth2Token:accessToken];
    [imapSession setUsername:email];
    // Use a different hostname if you oauth authenticate against a different provider
    [imapSession setHostname:@"imap.gmail.com"];
    [imapSession setPort:993];

    MCOSMTPSession * smtpSession = [[MCOSMTPSession alloc] init];
    [smtpSession setAuthType:MCOAuthTypeXOAuth2];
    [smtpSession setOAuth2Token:accessToken];
    [smtpSession setUsername:email];
}
```

On **iOS** substitute ```GTMOAuth2WindowController``` for ```GTMOAuth2ViewControllerTouch```. You will also need to initialize ```GTMOAuth2ViewControllerTouch``` slightly differently:

```objc
[[GTMOAuth2ViewControllerTouch alloc] initWithScope:@"https://mail.google.com/"
                                           clientID:CLIENT_ID
                                       clientSecret:CLIENT_SECRET
                                   keychainItemName:KEYCHAIN_NAME
                                           delegate:self
                                    finishedSelector:@selector(windowController:finishedWithAuth:error:)];

```

Finally, on iOS you need to dismiss  ```GTMOAuth2ViewControllerTouch``` in your finished selector.

## Implement manually

To gather a deeper understanding of the OAuth2 authentication process, refer to: [Gmail XOAUTH2 API](https://developers.google.com/gmail/xoauth2_protocol)

For a quick start you may follow this brief set of steps:

1. Set up a profile for your app in the [Google API Console](https://code.google.com/apis/console)

2. With your recently obtained `client_id` and `secret` 
load the following URL (everything goes in a single line):
```
https://accounts.google.com/o/oauth2/auth?client_id=[YOUR_CLIENT_ID]&
          redirect_uri=urn%3Aietf%3Awg%3Aoauth%3A2.0%3Aoob&
          response_type=code&scope=https%3A%2F%2Fmail.google.com%2F%20email&
          &access_type=offline
```

3. The user most follow instructions to authorize application access to Gmail.

4. After the user hits the "Accept" button it will be redirected to another page
where the access token will be issued.

5. Now from the app we need and authorization token, to get one we issue a POST request
the following URL: `https://accounts.google.com/o/oauth2/token` using these parameters:
 * `client_id`: This is the client id we got from step 1
 * `client_secret`: Client secret as we got it from step 1
 * `code`: This is the code we received in step 4
 * `redirect_uri`: This is a redirect URI where the access token will be sent, for non-web applications this is usually  `urn:ietf:wg:oauth:2.0:oob` (as we got from step 1)
 * `grant_type`: Always use the authorization_code parameter to retrieve an access and refresh tokens

6. After step 5 completes we receive a JSON object similar to:
```json
{
    "access_token":"1/fFAGRNJru1FTz70BzhT3Zg",
    "refresh_token":"1/fFAGRNJrufoiWEGIWEFJFJF",
    "expires_in":3920,
    "token_type":"Bearer"
}
```
The above output gives us the access_token, now we need to also retrieve the user's e-mail, 
to do that we need to perform an HTTP GET request to Google's UserInfo API using this URL: `https://www.googleapis.com/oauth2/v1/userinfo?access_token=[YOUR_ACCESS_TOKEN]`
this will return the following JSON output:
```json
{
    "id": "00000000000002222220000000",
    "email": "email@example.com",
    "verified_email": true
}
```

7. Use the "email field of the UserInfo request and "access_token" of the token request and call the following APIs:
```objc
MCOIMAPSession * imapSession = [[MCOIMAPSession alloc] init];
[imapSession setAuthType:MCOAuthTypeXOAuth2];
[imapSession setOAuth2Token:accessToken];
[imapSession setUsername:email];

MCOSMTPSession * smtpSession = [[MCOSMTPSession alloc] init];
[smtpSession setAuthType:MCOAuthTypeXOAuth2];
[smtpSession setOAuth2Token:accessToken];
[smtpSession setUsername:email];
```

## Examples
Mac and iOS examples implements OAuth 2.0 access.