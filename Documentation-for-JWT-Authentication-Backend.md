## Django settings
To use this, update your settings with these below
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
## To obtain authentication token use this endpoint
`/api-token-auth/`    
![gettoken](https://user-images.githubusercontent.com/30463224/36384148-4aa8f2a6-15c9-11e8-8a71-febfa1bf5d1d.PNG)     
## To refresh authentication token use this endpoint
`/api-token-refresh/`    
You need to include the original token to be able to refresh the token    
![refreshtoken](https://user-images.githubusercontent.com/30463224/36384195-6d053c38-15c9-11e8-8951-5648d4a84a41.PNG)      
## Usage of this Authentication App
Any view that implements this authentication class will now require a valid JWT Access token.       
![access](https://user-images.githubusercontent.com/33518817/36468628-14ef3fce-171f-11e8-8962-6feb25ff79cd.PNG)

