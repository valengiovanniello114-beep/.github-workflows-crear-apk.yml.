name: Crear APK
on:
  push:
  workflow_dispatch:
permissions:
  contents: write
jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - name: Generar proyecto
        run: |
          mkdir -p app/src/main/java/com/cliente/hax
          cat > settings.gradle <<'EOF'
          pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
          dependencyResolutionManagement { repositories { google(); mavenCentral() } }
          rootProject.name = "cliente"
          include ':app'
          EOF
          cat > app/build.gradle <<'EOF'
          plugins { id 'com.android.application' version '8.7.3' }
          android {
              namespace 'com.cliente.hax'
              compileSdk 35
              defaultConfig {
                  applicationId 'com.cliente.hax'
                  minSdk 24
                  targetSdk 34
                  versionCode 1
                  versionName '1.0'
              }
          }
          EOF
          cat > app/src/main/AndroidManifest.xml <<'EOF'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
              <uses-permission android:name="android.permission.INTERNET"/>
              <application android:label="HaxNova" android:icon="@drawable/logo" android:hardwareAccelerated="true">
                  <activity android:name=".MainActivity" android:exported="true"
                      android:screenOrientation="sensorLandscape"
                      android:configChanges="orientation|screenSize|keyboardHidden|keyboard"
                      android:windowSoftInputMode="adjustResize"
                      android:theme="@android:style/Theme.Black.NoTitleBar.Fullscreen">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN"/>
                          <category android:name="android.intent.category.LAUNCHER"/>
                      </intent-filter>
                  </activity>
              </application>
          </manifest>
          EOF
          cat > app/src/main/java/com/cliente/hax/MainActivity.java <<'EOF'
          package com.cliente.hax;

          import android.app.Activity;
          import android.graphics.Canvas;
          import android.graphics.Paint;
          import android.os.Bundle;
          import android.os.SystemClock;
          import android.view.*;
          import android.webkit.*;
          import android.view.inputmethod.EditorInfo;
          import android.view.inputmethod.InputConnection;
          import android.widget.*;

          public class MainActivity extends Activity {
              private WebView web;
              private static final String CHAT_JS =
                      "setInterval(function(){\n"
                      + "var f=document.querySelector('iframe');var d=f?f.contentDocument:document;\n"
                      + "if(!d||!d.head)return;\n"
                      + "var c=d.querySelector('.chatbox-view');var b=d.getElementById('hn-btn');\n"
                      + "if(!c){if(b)b.remove();return;}\n"
                      + "if(!d.getElementById('hn-css')){\n"
                      + "var s=d.createElement('style');s.id='hn-css';\n"
                      + "s.textContent='.chatbox-view{position:fixed!important;top:6px!important;left:56px!important;width:300px!important;height:auto!important;max-height:none!important;background:transparent!important;z-index:50;pointer-events:none;margin:0!important;padding:0!important}'\n"
                      + "+'.chatbox-view-contents{display:flex!important;flex-direction:column!important;height:auto!important;background:transparent!important}'\n"
                      + "+'.chatbox-view [data-hook=drag]{display:none!important}'\n"
                      + "+'.chatbox-view .input{display:none!important;order:-1;pointer-events:auto}'\n"
                      + "+'.chatbox-view.hn-abierto .input{display:flex!important}'\n"
                      + "+'.chatbox-view [data-hook=log]{flex:none!important;height:auto!important;max-height:105px!important;overflow:hidden!important;background:transparent!important;text-shadow:1px 1px 2px #000;font-size:13px}'\n"
                      + "+'#hn-btn{position:fixed;top:6px;left:6px;width:44px;height:36px;z-index:60;border:0;border-radius:8px;background:#244967;color:#fff;font-size:18px}';\n"
                      + "d.head.appendChild(s);}\n"
                      + "if(!b){\n"
                      + "b=d.createElement('button');b.id='hn-btn';b.textContent='\\uD83D\\uDCAC';\n"
                      + "b.onclick=function(){var x=d.querySelector('.chatbox-view');var i=x.querySelector('input');\n"
                      + "if(x.classList.toggle('hn-abierto'))i.focus();else i.blur();};\n"
                      + "d.body.appendChild(b);}\n"
                      + "var l=c.querySelector('[data-hook=log]');if(l)l.scrollTop=l.scrollHeight;\n"
                      + "if(!d.hnOk){d.hnOk=true;\n"
                      + "function cerrar(){setTimeout(function(){var x=d.querySelector('.chatbox-view');if(!x)return;x.classList.remove('hn-abierto');var i=x.querySelector('input');if(i)i.blur();},100);}\n"
                      + "d.addEventListener('keydown',function(e){if(e.key==='Enter'&&e.target.closest('.chatbox-view'))cerrar();},true);\n"
                      + "d.addEventListener('click',function(e){if(e.target.closest('[data-hook=send]'))cerrar();},true);}\n"
                      + "},500);\n";
              private FrameLayout raiz;

              @Override
              protected void onCreate(Bundle b) {
                  super.onCreate(b);
                  getWindow().addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON);
                  raiz = new FrameLayout(this);
                  web = new WebView(this) {

                      @Override
                      public InputConnection onCreateInputConnection(EditorInfo info) {
                          InputConnection c = super.onCreateInputConnection(info);
                          info.imeOptions |= EditorInfo.IME_FLAG_NO_EXTRACT_UI;
                          return c;
                      }
                  };
                  web.getSettings().setJavaScriptEnabled(true);
                  web.getSettings().setDomStorageEnabled(true);
                  web.setWebViewClient(new WebViewClient() {

                      @Override
                      public void onPageFinished(WebView v, String url) {
                          v.evaluateJavascript(CHAT_JS, null);
                      }
                  });
                  web.setWebChromeClient(new WebChromeClient());
                  raiz.addView(web, new FrameLayout.LayoutParams(-1, -1));

                  Gravity g = null;
                  control(true, Gravity.BOTTOM | Gravity.LEFT, 120);
                  control(false, Gravity.BOTTOM | Gravity.RIGHT, 110);
                  setContentView(raiz);
                  web.loadUrl("https://www.haxball.com/play");
                  web.requestFocus();
              }

              private int dp(int v) {
                  return (int) (v * getResources().getDisplayMetrics().density);
              }

              private void control(boolean joystick, int lado, int tam) {
                  FrameLayout.LayoutParams p = new FrameLayout.LayoutParams(dp(tam), dp(tam), lado);
                  p.setMargins(dp(14), 0, dp(14), dp(10));
                  raiz.addView(new Control(joystick), p);
              }

              private class Control extends View {
                  private final boolean joystick;
                  private final Paint pincel = new Paint(Paint.ANTI_ALIAS_FLAG);
                  private final int[] teclas = {KeyEvent.KEYCODE_DPAD_LEFT, KeyEvent.KEYCODE_DPAD_RIGHT,
                          KeyEvent.KEYCODE_DPAD_UP, KeyEvent.KEYCODE_DPAD_DOWN, KeyEvent.KEYCODE_X};
                  private final int[] scans = {105, 106, 103, 108, 45};
                  private final boolean[] activas = new boolean[5];
                  private final long[] inicios = new long[5];
                  private float px, py;

                  Control(boolean joystick) {
                      super(MainActivity.this);
                      this.joystick = joystick;
                  }

                  private void tecla(int i, boolean pulsada) {
                      if (activas[i] == pulsada) return;
                      activas[i] = pulsada;
                      if (pulsada) inicios[i] = SystemClock.uptimeMillis();
                      enviar(pulsada ? KeyEvent.ACTION_DOWN : KeyEvent.ACTION_UP, inicios[i], teclas[i], scans[i]);
                  }

                  @Override
                  public boolean onTouchEvent(MotionEvent e) {
                      int a = e.getActionMasked();
                      boolean toca = a != MotionEvent.ACTION_UP && a != MotionEvent.ACTION_CANCEL;
                      if (joystick) {
                          float r = getWidth() / 2f;
                          float dx = toca ? e.getX() - r : 0;
                          float dy = toca ? e.getY() - r : 0;
                          float d = (float) Math.hypot(dx, dy);
                          boolean mueve = d > r * 0.2f;
                          tecla(0, mueve && dx < -d * 0.38f);
                          tecla(1, mueve && dx > d * 0.38f);
                          tecla(2, mueve && dy < -d * 0.38f);
                          tecla(3, mueve && dy > d * 0.38f);
                          float k = d > r * 0.55f ? r * 0.55f / d : 1;
                          px = dx * k;
                          py = dy * k;
                      } else {
                          tecla(4, toca);
                      }
                      invalidate();
                      return true;
                  }

                  @Override
                  protected void onDraw(Canvas c) {
                      float r = getWidth() / 2f;
                      pincel.setStyle(Paint.Style.FILL);
                      pincel.setColor(activas[4] ? 0x77FFFFFF : 0x40FFFFFF);
                      c.drawCircle(r, r, r, pincel);
                      pincel.setColor(0xCCFFFFFF);
                      if (joystick) {
                          c.drawCircle(r + px, r + py, r * 0.4f, pincel);
                      } else {
                          c.drawCircle(r * 1.2f, r, r * 0.25f, pincel);
                          pincel.setStrokeWidth(r * 0.08f);
                          pincel.setStrokeCap(Paint.Cap.ROUND);
                          for (int i = -1; i <= 1; i++) {
                              float y = r + i * r * 0.22f;
                              c.drawLine(r * 0.45f, y, r * 0.75f, y, pincel);
                          }
                      }
                  }
              }
              private void enviar(int accion, long inicio, int tecla, int scan) {
                  web.dispatchKeyEvent(new KeyEvent(inicio, SystemClock.uptimeMillis(),
                          accion, tecla, 0, 0, KeyCharacterMap.VIRTUAL_KEYBOARD, scan));
              }

              @Override
              public void onBackPressed() {
                  web.loadUrl("https://www.haxball.com/play");
              }
          }
          EOF
          sed -i '/Gravity g = null;/d' app/src/main/java/com/cliente/hax/MainActivity.java
          mkdir -p app/src/main/res/drawable
          base64 -d > app/src/main/res/drawable/logo.png <<'EOF'
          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
          EOF
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'
      - run: gradle assembleDebug
      - name: Publicar APK
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          cp app/build/outputs/apk/debug/app-debug.apk HaxNova.apk
          gh release create "v${{ github.run_number }}" HaxNova.apk --repo "$GITHUB_REPOSITORY" --title "HaxNova ${{ github.run_number }}" --notes "APK"
