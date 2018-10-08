Here are the steps to take when upgrading google_sign_in from V0 to V1:

### Update in Google console

#### Get the Client secret

In V0, a Google OAuth 2.0 Client ID credential is needed, but only the Client ID part.

In V1, the Client secret is also needed. Go to the [API Console](https://console.developers.google.com/apis/credentials), find your project and existing credentials.

Copy the Client secret into your app's credentials (or secrets, or in an ENV variable depending on what you use).

#### Update the callback url

In V0, The callback url is `/auth/google_oauth2/callback`

In V1, it is `/google_sign_in/callback`

In the Google console, add the new callback url in **Authorised redirect URIs** section, for example, `https://example.com/google_sign_in/callback`.

### Add Google Auth Client Secret

Google Auth Client Secret must be added to the initializer. Here is an example using Rails secrets:

```diff
# config/initializers/google_sign_in_client_id.rb
- GoogleSignIn::Identity.client_id = Rails.application.secrets.google_auth_client_id
+ Rails.application.configure do
+   config.google_sign_in.client_id     = Rails.application.secrets.google_auth_client_id
+   config.google_sign_in.client_secret = Rails.application.secrets.google_auth_client_secret
+ end
```

### Remove Google JS assets and meta tags

Google JS assets and meta tags are not used anymore, so this `yield` can be removed:

```diff
# app/views/layouts/application.html.erb
- <%= yield :head %>
```

### Update the route, form helper, and controller method

In V0's `google_sign_in` form helper, the `:url` parameter is a path to a POST endpoint (create session). A `params[:google_id_token]` is passed to the controller method. 

In V1's `google_sign_in_button` form helper, it's replaced by a `:proceed_to` url (not path) to a `GET` endpoint (still for session creation). There is no more `params[:google_id_token]`, instead a `flash[:google_sign_in_token]` message is available with the same content.


#### Update the route

```diff
- resource :session, only: [:new, :create, :destroy]
+ resource :session, only: [:new, :destroy] do
+   get "create", to: "sessions#create", as: :create
+ end
```

#### Update the view

```diff
- <%= google_sign_in(url: session_path) do %>
-   <%= button_tag("Signin with Google") %>
- <% end %>
+ <%= google_sign_in_button "Signin with Google", proceed_to: create_session_url %>
```

:warning: you might have to update your CSS as well, depending on what you have inside the form in V0 (which is very permissive compared to V1).

#### Update the controller method

```diff
class SessionsController < ApplicationController
  def new
  end

  def create
    if user = authenticate_via_google
      cookies.signed[:user_id] = user.id
      redirect_to user
    else
      redirect_to new_session_url, alert: "authentication_failed"
    end
  end

  private
    def authenticate_via_google
-      if params[:google_id_token].present?
+      if flash[:google_sign_in_token].present?
-        User.find_by google_id: GoogleSignIn::Identity.new(params[:google_id_token]).user_id
+        User.find_by google_id: GoogleSignIn::Identity.new(flash[:google_sign_in_token]).user_id
      end
    end
end
```