# mi-primer-android
Se desarrolló una aplicación Android con soporte multilenguaje (español, inglés, francés y alemán) mediante archivos strings.xml. Se implementó una imagen de fondo en formato Nine-Patch para garantizar su adaptabilidad sin distorsión. Además, la interfaz se diseñó de manera responsive para soportar múltiples tamaños y orientaciones de pantalla.
PROYECTO FINAL – TravelSafe App
________________________________________
1. ESTRUCTURA
app/
 ├── java/com/travelsafe/
 │   └── MainActivity.java
 │
 ├── res/
 │   ├── layout/
 │   │   └── activity_main.xml
 │   ├── layout-land/
 │   │   └── activity_main.xml
 │   ├── drawable/
 │   │   └── background.9.png
 │   ├── values/
 │   │   └── strings.xml
 │   ├── values-en/
 │   │   └── strings.xml
 │   ├── values-fr/
 │   │   └── strings.xml
 │   ├── values-de/
 │   │   └── strings.xml
________________________________________
 2. IDIOMAS 
Español → values/strings.xml
<resources>
    <string name="titulo">Bienvenido</string>
    <string name="btn_ingresar">Ingresar</string>
</resources>
________________________________________
 Inglés → values-en/strings.xml
<resources>
    <string name="titulo">Welcome</string>
    <string name="btn_ingresar">Enter</string>
</resources>
________________________________________
Francés → values-fr/strings.xml
<resources>
    <string name="titulo">Bienvenue</string>
    <string name="btn_ingresar">Entrer</string>
</resources>
________________________________________
 Alemán → values-de/strings.xml
<resources>
    <string name="titulo">Willkommen</string>
    <string name="btn_ingresar">Eintreten</string>
</resources>
________________________________________
 3. FONDO NINE-PATCH
📌 Archivo obligatorio:
background.9.png
________________________________________
 4. DISEÑO PRINCIPAL
layout/activity_main.xml
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@drawable/background">

    <TextView
        android:id="@+id/txtTitulo"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/titulo"
        android:textSize="26sp"
        android:textColor="#FFFFFF"
        android:textStyle="bold"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintBottom_toTopOf="@id/btnIngresar"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"/>

    <Button
        android:id="@+id/btnIngresar"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/btn_ingresar"
        app:layout_constraintTop_toBottomOf="@id/txtTitulo"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"/>

</androidx.constraintlayout.widget.ConstraintLayout>
________________________________________
 5. DISEÑO HORIZONTAL
 layout-land/activity_main.xml
<LinearLayout
    android:orientation="horizontal"
    android:gravity="center"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@drawable/background">

    <TextView
        android:text="@string/titulo"
        android:textSize="22sp"
        android:textColor="#FFFFFF"
        android:layout_margin="10dp"/>

    <Button
        android:text="@string/btn_ingresar"
        android:layout_margin="10dp"/>

</LinearLayout>
________________________________________ 6. CÓDIGO JAVA
 MainActivity.java
package com.travelsafe;

import android.os.Bundle;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
    }
}
________________________________________
 7. SUBIR A GITHUB
Usa GitHub
git init
git add .
git commit -m "Proyecto Android multilenguaje"
git branch -M main
git remote add origin https://github.com/tu-usuario/TravelSafeApp.git
git push -u origin main
________________________________________

