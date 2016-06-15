***Android Manifest dosyasına şu satırları eklemeliyiz :***

`<uses-permission android:name="android.permission.INTERNET" />`<br>
`<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />`<br>
`<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />`

***
***Main Activity içinde kullanacağımız kontrol kodlarını yazmadan önce import edilmesi gereken nesneleri tanıtmalıyız :***

`import android.content.Context;`<br>
`import android.net.ConnectivityManager;`<br>
`import android.net.NetworkInfo;`

***


***Bu kısımdan sonrası için Main Activity class’ına gidiyoruz ve internet kontrolü yapacağımız kodları yazıyoruz :***

`private boolean internet_kontrol() {`<br>
    `ConnectivityManager cm = (ConnectivityManager) getSystemService(Context.CONNECTIVITY_SERVICE);`<br>
    `NetworkInfo netInfo = cm.getActiveNetworkInfo();`<br>
    `return netInfo != null && netInfo.isConnectedOrConnecting();`<br>
`}`

***
Uygulamada içi görüntüler

![](http://i0.wp.com/fatihtuzen.com/wp-content/uploads/2016/06/internet-kontrol-basarili.png?resize=210%2C400)

![](http://i0.wp.com/fatihtuzen.com/wp-content/uploads/2016/06/internet-kontrol-basarisiz.png?resize=210%2C400)
