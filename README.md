name: build-apk
on: [push, workflow_dispatch]
permissions:
  contents: read
jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'

      - name: montar projeto
        run: |
          mkdir -p app/src/main/java/app/painel3x app/src/main/res/layout app/src/main/assets

          cat > settings.gradle.kts <<'EOF'
          pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
          dependencyResolutionManagement { repositories { google(); mavenCentral() } }
          rootProject.name = "painel3x"
          include(":app")
          EOF

          cat > build.gradle.kts <<'EOF'
          plugins {
              id("com.android.application") version "8.5.2" apply false
              id("org.jetbrains.kotlin.android") version "1.9.24" apply false
          }
          EOF

          cat > gradle.properties <<'EOF'
          org.gradle.jvmargs=-Xmx2048m
          android.useAndroidX=true
          kotlin.code.style=official
          EOF

          cat > app/build.gradle.kts <<'EOF'
          plugins { id("com.android.application"); id("org.jetbrains.kotlin.android") }
          android {
              namespace = "app.painel3x"
              compileSdk = 34
              defaultConfig {
                  applicationId = "app.painel3x"
                  minSdk = 24
                  targetSdk = 34
                  versionCode = 1
                  versionName = "1.0"
              }
              buildTypes { release { isMinifyEnabled = false } }
              compileOptions {
                  sourceCompatibility = JavaVersion.VERSION_17
                  targetCompatibility = JavaVersion.VERSION_17
              }
              kotlinOptions { jvmTarget = "17" }
          }
          dependencies {
              implementation("androidx.appcompat:appcompat:1.7.0")
              implementation("androidx.webkit:webkit:1.11.0")
          }
          EOF

          cat > app/src/main/AndroidManifest.xml <<'EOF'
          <?xml version="1.0" encoding="utf-8"?>
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
              <uses-permission android:name="android.permission.INTERNET" />
              <uses-permission android:name="android.permission.VIBRATE" />
              <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
              <application
                  android:allowBackup="true"
                  android:label="Painel 3x"
                  android:supportsRtl="true"
                  android:usesCleartextTraffic="true"
                  android:theme="@style/Theme.AppCompat.NoActionBar">
                  <activity
                      android:name=".MainActivity"
                      android:exported="true"
                      android:configChanges="orientation|screenSize|keyboardHidden"
                      android:windowSoftInputMode="adjustResize">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN" />
                          <category android:name="android.intent.category.LAUNCHER" />
                      </intent-filter>
                  </activity>
              </application>
          </manifest>
          EOF

          cat > app/src/main/res/layout/activity_main.xml <<'EOF'
          <?xml version="1.0" encoding="utf-8"?>
          <FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
              android:id="@+id/root"
              android:layout_width="match_parent"
              android:layout_height="match_parent"
              android:background="#0A0A0E">

              <WebView
                  android:id="@+id/game"
                  android:layout_width="match_parent"
                  android:layout_height="match_parent" />

              <LinearLayout
                  android:id="@+id/box"
                  android:layout_width="340dp"
                  android:layout_height="wrap_content"
                  android:layout_margin="10dp"
                  android:orientation="vertical"
                  android:background="#14141B"
                  android:elevation="12dp">

                  <LinearLayout
                      android:id="@+id/handle"
                      android:layout_width="match_parent"
                      android:layout_height="wrap_content"
                      android:orientation="horizontal"
                      android:gravity="center_vertical"
                      android:paddingHorizontal="10dp"
                      android:paddingVertical="7dp"
                      android:background="#1B1B24">

                      <TextView
                          android:layout_width="wrap_content"
                          android:layout_height="wrap_content"
                          android:text="::"
                          android:textColor="#9A9AAB"
                          android:textSize="13sp"
                          android:paddingEnd="7dp" />

                      <TextView
                          android:id="@+id/title"
                          android:layout_width="0dp"
                          android:layout_weight="1"
                          android:layout_height="wrap_content"
                          android:text="Painel 3x+"
                          android:textColor="#F3F3F7"
                          android:textStyle="bold"
                          android:textSize="12sp" />

                      <TextView
                          android:id="@+id/col"
                          android:layout_width="wrap_content"
                          android:layout_height="wrap_content"
                          android:text="-"
                          android:textColor="#9A9AAB"
                          android:textSize="17sp"
                          android:paddingHorizontal="8dp" />
                  </LinearLayout>

                  <WebView
                      android:id="@+id/panel"
                      android:layout_width="match_parent"
                      android:layout_height="320dp"
                      android:background="#0A0A0E" />
              </LinearLayout>
          </FrameLayout>
          EOF

          cat > app/src/main/java/app/painel3x/MainActivity.kt <<'EOF'
          package app.painel3x

          import android.Manifest
          import android.annotation.SuppressLint
          import android.app.Notification
          import android.app.NotificationChannel
          import android.app.NotificationManager
          import android.content.pm.PackageManager
          import android.os.Build
          import android.os.Bundle
          import android.view.MotionEvent
          import android.view.View
          import android.view.WindowManager
          import android.webkit.JavascriptInterface
          import android.webkit.WebChromeClient
          import android.webkit.WebResourceRequest
          import android.webkit.WebView
          import android.webkit.WebViewClient
          import android.widget.FrameLayout
          import android.widget.LinearLayout
          import android.widget.TextView
          import androidx.appcompat.app.AppCompatActivity
          import androidx.webkit.WebViewCompat
          import androidx.webkit.WebViewFeature

          class MainActivity : AppCompatActivity() {

              private lateinit var game: WebView
              private lateinit var panel: WebView
              private lateinit var box: LinearLayout
              private var panelReady = false
              private var params = ""
              private var aberto = true

              @SuppressLint("SetJavaScriptEnabled")
              override fun onCreate(state: Bundle?) {
                  super.onCreate(state)
                  setContentView(R.layout.activity_main)
                  window.addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON)

                  game = findViewById(R.id.game)
                  panel = findViewById(R.id.panel)
                  box = findViewById(R.id.box)
                  params = getSharedPreferences("av", MODE_PRIVATE).getString("p", "") ?: ""

                  if (Build.VERSION.SDK_INT >= 33 &&
                      checkSelfPermission(Manifest.permission.POST_NOTIFICATIONS) != PackageManager.PERMISSION_GRANTED
                  ) requestPermissions(arrayOf(Manifest.permission.POST_NOTIFICATIONS), 1)

                  game.settings.apply {
                      javaScriptEnabled = true
                      domStorageEnabled = true
                      databaseEnabled = true
                      mediaPlaybackRequiresUserGesture = false
                      userAgentString = userAgentString.replace("; wv", "")
                  }
                  game.webViewClient = object : WebViewClient() {
                      override fun shouldOverrideUrlLoading(v: WebView, r: WebResourceRequest) = false
                  }
                  game.webChromeClient = WebChromeClient()
                  game.addJavascriptInterface(Bridge(), "AndroidBridge")
                  if (WebViewFeature.isFeatureSupported(WebViewFeature.DOCUMENT_START_SCRIPT)) {
                      WebViewCompat.addDocumentStartJavaScript(game, INJECT, setOf("*"))
                  }

                  panel.settings.javaScriptEnabled = true
                  panel.setBackgroundColor(0xFF0A0A0E.toInt())
                  panel.webViewClient = object : WebViewClient() {
                      override fun onPageFinished(v: WebView, u: String) { panelReady = true }
                  }
                  panel.loadUrl("file:///android_asset/panel.html")

                  findViewById<View>(R.id.col).setOnClickListener { recolher() }
                  arrastavel(findViewById(R.id.handle))

                  box.post {
                      val w = resources.displayMetrics.widthPixels
                      box.layoutParams = (box.layoutParams as FrameLayout.LayoutParams).apply {
                          width = minOf((340 * resources.displayMetrics.density).toInt(), w - 20)
                          leftMargin = w - width - 20
                          topMargin = 120
                      }
                  }

                  if (state == null) game.loadUrl("https://958xa5tj.com/")
              }

              private fun recolher() {
                  aberto = !aberto
                  panel.visibility = if (aberto) View.VISIBLE else View.GONE
                  findViewById<TextView>(R.id.col).text = if (aberto) "-" else "+"
                  findViewById<TextView>(R.id.title).text = if (aberto) "Painel 3x+" else "3x+"
              }

              @SuppressLint("ClickableViewAccessibility")
              private fun arrastavel(h: View) {
                  var dx = 0f
                  var dy = 0f
                  var l = 0
                  var t = 0
                  h.setOnTouchListener { _, e ->
                      val lp = box.layoutParams as FrameLayout.LayoutParams
                      when (e.action) {
                          MotionEvent.ACTION_DOWN -> {
                              dx = e.rawX; dy = e.rawY; l = lp.leftMargin; t = lp.topMargin; true
                          }
                          MotionEvent.ACTION_MOVE -> {
                              val root = findViewById<View>(R.id.root)
                              lp.leftMargin = (l + (e.rawX - dx)).toInt().coerceIn(0, root.width - box.width)
                              lp.topMargin = (t + (e.rawY - dy)).toInt().coerceIn(0, root.height - box.height - 20)
                              box.layoutParams = lp; true
                          }
                          else -> false
                      }
                  }
              }

              override fun onSaveInstanceState(o: Bundle) {
                  super.onSaveInstanceState(o); game.saveState(o)
              }

              override fun onBackPressed() {
                  if (game.canGoBack()) game.goBack() else super.onBackPressed()
              }

              private fun toPanel(js: String) {
                  if (!panelReady) return
                  runOnUiThread { panel.evaluateJavascript(js, null) }
              }

              inner class Bridge {
                  @JavascriptInterface
                  fun round(m: Double, t: Long) { toPanel("AV.round($m,$t)") }

                  @JavascriptInterface
                  fun params(op: String, user: String, cur: String, token: String) {
                      params = "$op|$user|$cur|$token"
                      getSharedPreferences("av", MODE_PRIVATE).edit().putString("p", params).apply()
                  }

                  @JavascriptInterface
                  fun openGame() {
                      runOnUiThread {
                          val p = params.split("|")
                          val url = if (p.size == 4 && p[3].isNotEmpty())
                              "https://aviator-next.spribegaming.com/?user=${p[1]}&token=${p[3]}&operator=${p[0]}&currency=${p[2]}&game=aviator&lang=pt"
                          else "https://958xa5tj.com/main/inicio"
                          game.loadUrl(url)
                      }
                  }

                  @JavascriptInterface
                  fun vibrate() {
                      runOnUiThread {
                          val v = getSystemService(VIBRATOR_SERVICE) as android.os.Vibrator
                          v.vibrate(180)
                      }
                  }

                  @JavascriptInterface
                  fun notify(score: Int, drought: Int, target: Double) {
                      runOnUiThread { alerta(score, drought, target) }
                  }
              }

              private fun alerta(score: Int, drought: Int, target: Double) {
                  if (Build.VERSION.SDK_INT >= 33 &&
                      checkSelfPermission(Manifest.permission.POST_NOTIFICATIONS) != PackageManager.PERMISSION_GRANTED
                  ) return
                  val nm = getSystemService(NotificationManager::class.java)
                  val ch = NotificationChannel("av", "Alertas 3x+", NotificationManager.IMPORTANCE_HIGH)
                  ch.enableVibration(true)
                  ch.vibrationPattern = longArrayOf(0, 120, 70, 120)
                  nm.createNotificationChannel(ch)
                  val n = Notification.Builder(this, "av")
                      .setSmallIcon(android.R.drawable.ic_dialog_info)
                      .setContentTitle("ENTRAR 3x+ - score $score")
                      .setContentText("Seca de $drought rodadas. Alvo " + "%.2f".format(target) + "x")
                      .setAutoCancel(true)
                      .build()
                  nm.notify(1, n)
              }

              companion object {
                  const val INJECT = """
          (function(){
            if(window.__AVX)return; window.__AVX=1;
            var rx=/^\d{1,4}[.,]\d{1,2}x$/i, seen={};
            try{
              var p=new URLSearchParams(location.search);
              if(p.get('token'))AndroidBridge.params(p.get('operator')||'',p.get('user')||'',p.get('currency')||'BRL',p.get('token'));
            }catch(e){}
            function push(v){
              v=parseFloat(String(v).replace(',','.')); if(!(v>1))return;
              var k=v+'@'+Math.floor(Date.now()/2000); if(seen[k])return; seen[k]=1;
              try{AndroidBridge.round(v,Date.now())}catch(e){}
            }
            function scan(){
              var a=[].slice.call(document.querySelectorAll('div,span')).filter(function(e){
                var t=(e.textContent||'').trim();
                return t.length<8 && rx.test(t) && !e.children.length;
              });
              a.map(function(e){return e.textContent.trim()}).reverse().forEach(push);
            }
            setInterval(scan,800); scan();
          })();
          """
              }
          }
          EOF

          cat > app/src/main/assets/panel.html <<'EOF'
          <!doctype html>
          <html lang="pt-BR"><head><meta charset="utf-8">
          <meta name="viewport" content="width=device-width,initial-scale=1">
          <style>
          :root{--bg:#0a0a0e;--card:#14141b;--card2:#1b1b24;--line:#2a2a36;--red:#ff2d4b;--grn:#22e07a;--amb:#ffb020;--txt:#f3f3f7;--mut:#9a9aab}
          *{box-sizing:border-box}
          body{margin:0;background:var(--bg);color:var(--txt);font:13px Inter,system-ui,sans-serif}
          .hd{display:flex;align-items:center;gap:8px;padding:8px 11px;border-bottom:1px solid var(--line)}
          h1{font-size:11.5px;margin:0;font-weight:600}
          .dot{margin-left:auto;width:8px;height:8px;border-radius:50%;background:#6d6d7d}
          .dot.live{background:var(--grn);box-shadow:0 0 8px var(--grn)}
          .wrap{padding:10px}
          .live{display:grid;grid-template-columns:1fr auto;gap:9px;align-items:center;background:var(--card);border:1px solid var(--line);border-radius:10px;padding:7px 9px}
          .ph{font-size:9px;color:var(--mut);text-transform:uppercase}
          .big{font-size:20px;font-weight:700}
          .sig{margin-top:7px;border-radius:11px;padding:10px;border:1px solid var(--line);background:var(--card);position:relative;overflow:hidden}
          .lbl{font-size:9.5px;letter-spacing:1.4px;text-transform:uppercase;color:var(--mut)}
          .act{font-size:21px;font-weight:800;margin:1px 0 3px}
          .hint{font-size:10.5px;color:var(--mut)}
          .sig.forte{background:rgba(34,224,122,.16);border-color:rgba(34,224,122,.5)}
          .sig.forte .act{color:var(--grn)}
          .sig.entrar{background:rgba(255,176,32,.14);border-color:rgba(255,176,32,.45)}
          .sig.entrar .act{color:var(--amb)}
          .sig.frio{background:rgba(255,45,75,.13);border-color:rgba(255,45,75,.4)}
          .sig.frio .act{color:var(--red)}
          .m{display:grid;grid-template-columns:repeat(4,1fr);gap:4px;margin-top:7px}
          .m div{background:rgba(0,0,0,.3);border:1px solid var(--line);border-radius:6px;padding:4px 5px}
          .m b{display:block;font-size:12.5px}
          .m span{font-size:8.5px;color:var(--mut);text-transform:uppercase}
          .chips{display:flex;gap:4px;overflow-x:auto;padding:7px 0 2px}
          .chip{flex:0 0 auto;min-width:38px;text-align:center;padding:4px 5px;border-radius:6px;font-size:10px;font-weight:600;background:#191922;color:#6d6d7d;border:1px solid #22222d}
          .chip.h{background:rgba(34,224,122,.12);color:var(--grn);border-color:rgba(34,224,122,.4)}
          .chip.h.gold{background:rgba(255,176,32,.14);color:var(--amb);border-color:rgba(255,176,32,.4)}
          .row{display:flex;gap:6px;margin-top:7px}
          .btn{flex:1;background:var(--card2);color:var(--txt);border:1px solid var(--line);border-radius:8px;padding:8px;font-size:11.5px;font-weight:600}
          .btn.p{background:var(--red);color:#fff;border:0}
          .kv{display:grid;grid-template-columns:1fr auto;font-size:10.5px;padding:2px 0;border-bottom:1px dashed #20202b}
          .kv span{color:var(--mut)}
          .flash{position:absolute;inset:0;background:var(--grn);opacity:0;pointer-events:none}
          .flash.go{animation:fl .9s ease-out}
          @keyframes fl{0%{opacity:.55}100%{opacity:0}}
          </style></head><body>
          <div class="hd"><h1>Painel 3x+</h1><div class="dot" id="dot"></div></div>
          <div class="wrap">
            <div class="live">
              <div><div class="ph">rodada</div><div class="big" id="val">1.00x</div></div>
              <div style="text-align:right"><div class="ph">seca</div><div class="big" id="dr">0</div></div>
            </div>
            <div class="sig frio" id="card"><div class="flash" id="fl"></div>
- name: compilar apk
        run: gradle assembleDebug --no-daemon --stacktrace

      - name: publicar apk
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: panel3x-apk
          path: app/build/outputs/apk/debug/*.apk
          if-no-files-found: error
- name: compilar apk
        run: gradle assembleDebug --no-daemon --stacktrace

      - name: publicar apk
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: panel3x-apk
          path: app/build/outputs/apk/debug/*.apk
          if-no-files-found: error
