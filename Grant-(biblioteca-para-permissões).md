**Grant - biblioteca para lidar com permissões em tempo de execução**

Para entender melhor a razão de uso dessa biblioteca, é só olhar nas seções *What can this library do?* e *Why is this library needed?* do link a seguir:
https://github.com/anthonycr/Grant

Como usar:
Declarar as permissões necessárias na string `permissionsToRequest` e implementar o método `requestPermissionsIfNecessaryForResult()`

    String[] permissionsToRequest = new String[] {Manifest.permission.READ_EXTERNAL_STORAGE, Manifest.permission.WRITE_EXTERNAL_STORAGE};
                PermissionsManager.getInstance().requestPermissionsIfNecessaryForResult(NovoAnuncioActivity.this, permissionsToRequest, new PermissionsResultAction() {

                    @Override
                    //ações a executar se as permissões forem concedidas
                    public void onGranted() {

                    }

                    @Override
                    //ações a executar se as permissões forem negadas
                    public void onDenied(String permission) {

                        Snackbar.make(view, "Desculpe, mas precisamos de acesso ao sistema de arquivos", Snackbar.LENGTH_LONG)
                                .setAction("Action", null).show();
                    }
                });

Implementar o método `onRequestPermissionsResult()` (fora do `onCreate()`)

     @Override
        public void onRequestPermissionsResult(int requestCode, @NonNull String[] permissions, @NonNull int[] grantResults) {
            PermissionsManager.getInstance().notifyPermissionsChange(permissions, grantResults);
        }

**Importante: não esquecer de declarar as permissões no `AndroidManifest.xml`!**

    <uses-permission android:name="android.permission.PERMISSION" />