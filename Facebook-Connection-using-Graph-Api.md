 ## Need to Create Developer acccount for Facebook  
     * Create app for development purpose
 
<img width="1881" height="947" alt="image" src="https://github.com/user-attachments/assets/8996028f-4a7a-40e3-82d4-a9168c82de75" />
  
     * Name field and select use case for using app , then give valid email id 

<img width="1898" height="958" alt="image" src="https://github.com/user-attachments/assets/6e747314-48c1-4663-b21e-08aeb7bc1ae0" />

     * Select app type and details

<img width="1907" height="1004" alt="image" src="https://github.com/user-attachments/assets/76cfbb4c-b7c8-47a0-8495-9a2c43308b5f" />
  
    * After redirect to dashboard page

<img width="1919" height="988" alt="image" src="https://github.com/user-attachments/assets/079bc2fb-75b1-48b8-80a3-6977c69f4a32" />
    
    * Kindly get the app Id and app Secret

<img width="1919" height="979" alt="image" src="https://github.com/user-attachments/assets/b3e1aa3f-424f-4984-a6da-e115768550c4" />
    
    * Add Domain url and privacy url for using this api  

<img width="1919" height="1006" alt="image" src="https://github.com/user-attachments/assets/3189a0bc-f511-499d-82cd-de461304c606" />
    
     * Add platform for to add website url

<img width="1886" height="1000" alt="image" src="https://github.com/user-attachments/assets/260a81dd-b66a-47ec-aca6-80322cca9849" />
    
      *  Fb login using trigger javascript Sdk method in js file with user acccess token also get this response

           
<img width="733" height="861" alt="image" src="https://github.com/user-attachments/assets/0cec869c-10ab-4794-a5f6-a8943649b8f8" />

    * Notes :  Login code example Link api document : https://developers.facebook.com/docs/facebook-login/web      

    * backend Curl for access users data 
            **curl -i -X GET "https://graph.facebook.com/v20.0/me/accounts?access_token={USER_ACCESS_TOKEN}**
          
    * User access token based get page token for get reviews that page
           **curl -X GET https://graph.facebook.com/v20.0/oauth/access_token?grant_type=fb_exchange_token&client_id={APP_ID}&client_secret={APP_SECRET}**
          
    * Document Checking Tool for Api - **https://developers.facebook.com/tools/explorer/**.

    * Fb Page reviews Get Curl 

           
<img width="843" height="365" alt="image" src="https://github.com/user-attachments/assets/adc094b6-5bc3-49eb-bf34-5d2fceeed83d" />

    * Curl Example response data
     
<img width="744" height="689" alt="image" src="https://github.com/user-attachments/assets/5790b00f-de24-4236-9685-a0be2ef363cd" />


    * if we need to access public profile or reviews need check permission should be available or not mandary for api request url params(**Mandary**)

<img width="1920" height="1009" alt="image" src="https://github.com/user-attachments/assets/b494ccdd-d3b4-4249-a53f-112c280c547f" />
   
    * Must can be check Add permissions: pages_read_engagement, pages_show_list, pages_read_user_content

    * While using live mode need enable app review request

<img width="1919" height="968" alt="image" src="https://github.com/user-attachments/assets/d15094e1-abdf-4bdb-a62f-e2e8156393d1" />


## Code Block

*  FrontEnd

 

``` 
<script>
  window.fbAsyncInit = function() {
    FB.init({
      appId      : 'YOUR_APP_ID',    
      cookie     : true,
      xfbml      : true,
      version    : 'v20.0'
    });
  };

  (function(d, s, id){
     var js, fjs = d.getElementsByTagName(s)[0];
     if (d.getElementById(id)) {return;}
     js = d.createElement(s); js.id = id;
     js.src = "https://connect.facebook.net/en_US/sdk.js";
     fjs.parentNode.insertBefore(js, fjs);
   }(document, 'script', 'facebook-jssdk'));

  function loginWithFacebook() {
    FB.login(function(response) {
      if (response.authResponse) {
        console.log("FB Login success:", response);

        // Send token to Laravel backend
        fetch("/auth/facebook", {
          method: "POST",
          headers: {
            "Content-Type": "application/json",
            "X-CSRF-TOKEN": "{{ csrf_token() }}"
          },
          body: JSON.stringify({ accessToken: response.authResponse.accessToken })
        })
        .then(res => res.json())
        .then(data => console.log("Laravel response:", data));
      } else {
        console.log("Login cancelled or not authorized.");
      }
    }, {scope: 'public_profile,email'});
  }
</script>

<button onclick="loginWithFacebook()" class="btn btn-primary">Login with Facebook</button>

```

* Backend Reviews get Curl

 * Page access token get 

```
  https://graph.facebook.com/v20.0/oauth/access_token?
  grant_type=fb_exchange_token&
  client_id={APP_ID}&
  client_secret={APP_SECRET}
```

```
$PAGE_ID = "YOUR_PAGE_ID";
$ACCESS_TOKEN = "YOUR_PAGE_ACCESS_TOKEN";

$url = "https://graph.facebook.com/v20.0/$PAGE_ID/ratings?fields=reviewer{name,pic},review_text,rating,created_time&access_token=$ACCESS_TOKEN";

$ch = curl_init();
curl_setopt($ch, CURLOPT_URL, $url);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);

$response = curl_exec($ch);
curl_close($ch);

$data = json_decode($response, true);

dd($data);
```








