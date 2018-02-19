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
    'rest_api'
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
To obtain authentication token use this endpoint
`/api-token-auth/`    

To refresh authentication token use this endpoint
`/api-token-refresh/`    

To verify authentication token use this endpoint
`/api-token-verify/`