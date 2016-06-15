Bu yazıda android ile internet kontrolü yapabilmemizi sağlayan kodları paylaşacağım.

Öncelikle bu kodları kullanabilmek için özel izinleri almamız gerekmektedir.

Android Manifest dosyasına şu satırları eklemeliyiz :

<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
 

Main Activity içinde kullanacağımız kontrol kodlarını yazmadan önce import edilmesi gereken nesneleri tanıtmalıyız :

import android.content.Context;
import android.net.ConnectivityManager;
import android.net.NetworkInfo;
 

Bu kısımdan sonrası için Main Activity class’ına gidiyoruz ve internet kontrolü yapacağımız kodları yazıyoruz :

private boolean internet_kontrol() {
    ConnectivityManager cm = (ConnectivityManager) getSystemService(Context.CONNECTIVITY_SERVICE);
    NetworkInfo netInfo = cm.getActiveNetworkInfo();
    return netInfo != null && netInfo.isConnectedOrConnecting();
}
burada oluşturduğumuz boolean türünden bir method sayesinde içeride kontrol yapılan kodlar çalışır ise bize “true” çalışmaz ise “false” değeri dönecektir.

Bunun kullanımı ise tamamen size kalmıştır ister bir butona bağlayın istersenizde uygulama ilk başlarken kontrol edilsin.

Örnek olarak buton altında nasıl kullanıldığını kısaca gösterelim.(Buton id’si kontrol olarak tanımlanmıştır)

Button kontrol = (Button) findViewById(R.id.kontrol);
 
kontrol.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        if(internet_kontrol())
            Toast.makeText(MainActivity.this, "İnternet bağlantısı var - başarılı", Toast.LENGTH_SHORT).show();
        else
            Toast.makeText(MainActivity.this, "İnternet bağlantısı yok - başarısız", Toast.LENGTH_SHORT).show();
    }
});

Uygulama içi görüntüler

![](http://i0.wp.com/fatihtuzen.com/wp-content/uploads/2016/06/internet-kontrol-basarili.png)
![](http://i0.wp.com/fatihtuzen.com/wp-content/uploads/2016/06/internet-kontrol-basarisiz.png)