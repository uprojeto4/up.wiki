### AndroidPermissionX

Biblioteca para lidar com permissões. Uso:

create a PermissionCompat.Builder instance

`PermissionCompat.Builder builder = new PermissionCompat.Builder(Context);`

add Permissions Array

`builder.addPermissions(new String[]{Manifest.permission.CAMERA});`

to show Rationale Dialog when `shouldShowRequestPermissionRationale()` return true , to explain why need the permission

`builder.addPermissionRationale("say why need the permission");`

add OnRequestPermissionsCallBack,like:

`builder.addRequestPermissionsCallBack(new OnRequestPermissionsCallBack() {
                    @Override
                    public void onGrant() {
                        //do something
                    }

                    @Override
                    public void onDenied(String permission) {
                        Log.e(TAG, permission + "Denied");
                    }
                })`

request permission

`builder.build().request();`