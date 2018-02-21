## Django settings
To use this, update your settings with these below:
```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'rest_framework',
    'jwt_auth',
]
REST_FRAMEWORK = {
    'DEFAULT_PERMISSION_CLASSES': (
        'rest_framework.permissions.IsAuthenticated',
    ),
    'DEFAULT_AUTHENTICATION_CLASSES': (
        'rest_framework_jwt.authentication.JSONWebTokenAuthentication',
        'rest_framework.authentication.SessionAuthentication',
        'rest_framework.authentication.BasicAuthentication',
    ),
}

JWT_AUTH = {
    'JWT_EXPIRATION_DELTA': datetime.timedelta(hours = 1),
    'JWT_ALLOW_REFRESH': True,
    'JWT_VERIFY': True,
}   
```

## Views to get User data
```
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('token/', include('jwt_auth.urls')),
]
```
There will be 3 endpoints for getting token, refreshing token, and verifying token.   
`/api-token-auth/`     
`/api-token-refresh/`      
`/api-token-verify/`      
All endpoints requires to use POST method.      
```
POST /api-token-auth/     Gets JWT authentication token     
POST /api-token-refresh/  Refreshes JWT authentication token      
POST /api-token-verify/   Verifies JWT authentication token       
```
## To obtain authentication token use this endpoint
`/api-token-auth/`      
You need to include username and password inside the body for it to work.    
![gettoken](https://user-images.githubusercontent.com/30463224/36384148-4aa8f2a6-15c9-11e8-8a71-febfa1bf5d1d.PNG)     
## To refresh authentication token use this endpoint
`/api-token-refresh/`    
You need to include the original token to be able to refresh the token.    
![newrefresh](https://user-images.githubusercontent.com/33518817/36469587-aca9cf7a-1722-11e8-9d6a-c232075a7ab3.PNG)       
## To verify the token is working use this endpoint
`/api-token-verify/`     
The token must be inside the body for it to return a 200 response. Otherwise, it will return a 400 Bad Request as well as an error identifying why the token was invalid.               
![verify](https://user-images.githubusercontent.com/33518817/36468916-40893210-1720-11e8-90a4-f3d832616931.PNG)      
      
## Usage of this Authentication App
Any view that implements this authentication class will now require a valid JWT Access token.     
To authenticate simply use a Authorization Header with JWT attached at the start of the token.             
![access](https://user-images.githubusercontent.com/33518817/36469695-12d02a7e-1723-11e8-95c3-226c2164ca9c.PNG)

