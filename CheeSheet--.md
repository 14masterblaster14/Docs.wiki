1.	Java 8: 
 
 
 
 
2.	Material Design : 
a.	Options and Actions :
Actions: The events present outside 
Options: The events present inside 

b.	Context Menu : 
If user selects any view for log time i.e. long hold then it should give the other options.

c.	Back Button on Activity :

 

<menu xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    tools:context="com.example.a24materialdesign.MainActivity">
    <item
        android:id="@+id/action_settings"
        android:orderInCategory="100"
        android:title="@string/action_settings"
        app:showAsAction="never" />

    <item
        android:id="@+id/action_help"
        android:orderInCategory="101"
        android:title="@string/action_help"
        app:showAsAction="never" />

    <item
        android:id="@+id/action_profile"
        android:icon="@drawable/ic_person_black_24dp"
        android:orderInCategory="102"
        android:title="@string/action_profile"
        app:showAsAction="always" />

</menu>

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        Toolbar toolbar = (Toolbar) findViewById(R.id.toolbar);
        setSupportActionBar(toolbar);

        FloatingActionButton fab = (FloatingActionButton) findViewById(R.id.fab);
        fab.setOnClickListener(view -> Snackbar.make(view, "Replace with your own action", Snackbar.LENGTH_LONG)
                .setAction("Action", null).show());

        //Enabling Context Menu
        registerForContextMenu(findViewById(R.id.UserName));
    }

    @Override
    public boolean onCreateOptionsMenu(Menu menu) {
        // Inflate the menu; this adds items to the action bar if it is present.
        getMenuInflater().inflate(R.menu.menu_main, menu);
        return true;
    }

    @Override
    public boolean onOptionsItemSelected(MenuItem item) {
        // Handle action bar item clicks here. The action bar will
        // automatically handle clicks on the Home/Up button, so long
        // as you specify a parent activity in AndroidManifest.xml.
        int id = item.getItemId();

        //noinspection SimplifiableIfStatement
        if (id == R.id.action_settings) {
            Toast.makeText(this, "Settings", Toast.LENGTH_LONG).show();
        } else if (id == R.id.action_profile) {
            Toast.makeText(this, "Profile", Toast.LENGTH_LONG).show();
            startActivity(new Intent(this,ProfileActivity.class));
        } else if (id == R.id.action_help){
            Toast.makeText(this, "Help", Toast.LENGTH_LONG).show();
        }

        // return super.onOptionsItemSelected(item);

        return true;
    }

    // This method will be used if you want to change the options dynamically
    // i.e. options will be changed runtime if you select any options on the screen
    @Override
    public boolean onPrepareOptionsMenu(Menu menu) {
        return super.onPrepareOptionsMenu(menu);
    }

    @Override
    public void onCreateContextMenu(ContextMenu menu, View v, ContextMenu.ContextMenuInfo menuInfo) {
        super.onCreateContextMenu(menu, v, menuInfo);

        if (v.getId() == R.id.UserName) {
            menu.add(100, 1, 0, "Cut");
            menu.add(100, 2, 1, "Copy");
        }
    }

    @Override
    public boolean onContextItemSelected(MenuItem item) {
        if (item.getItemId() == 1) {
            Toast.makeText(this, "Cut", Toast.LENGTH_LONG).show();
        } else {
            Toast.makeText(this, "Copy", Toast.LENGTH_LONG).show();
        }


        // return super.onContextItemSelected(item);
        return true;
    }
}

public class ProfileActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_profile);
        Toolbar toolbar = (Toolbar) findViewById(R.id.toolbar);
        setSupportActionBar(toolbar);

        FloatingActionButton fab = (FloatingActionButton) findViewById(R.id.fab);
        fab.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                Snackbar.make(view, "Replace with your own action", Snackbar.LENGTH_LONG)
                        .setAction("Action", null).show();
            }
        });

        getSupportActionBar().setDisplayHomeAsUpEnabled(true);
    }

    @Override
    public boolean onOptionsItemSelected(MenuItem item) {

        if (item.getItemId() == android.R.id.home) finish();
        //return super.onOptionsItemSelected(item);
        return true;
    }
}




3.	Navigation Drawer :
( New Module  Navigation Drawer Activity)

4.	Asynchronous Task :

•	If user touches your activity, and if your program doesn't respond to user events with in 5 seconds, android will not tolerate it and it force closes your application. this error is called as ANR (Application Not Responding).
•	Only Main thread allows to update and touch the views. So we need to maintain two threads i.e. “Main/UI thread” and “Worker Thread”.
•	Asynchronous task : Communication between main thread and workers thread.
•	Async task works in three phases i.e. onPreExecute, doInBackground and onPostExecute.

(a)	Normal Thread ( Not Suitable and Not recommended) :
----------- without lambda exp --------

private void threadRun() {
    new Thread( new Runnaable(){
@Override
    public void run() {

        TextView textview = (TextView) findViewById(R.id.TxtView);
        for (int i = 0; i < 100; i++) {
            try {
                Thread.sleep(500);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
            textview.setText(String.valueOf(i));  // Kill your app
        }
	}
    }).start();
}

----------- with lambda exp --------

private void threadRun() {
    new Thread(() -> {

        TextView textview = (TextView) findViewById(R.id.TxtView);
        for (int i = 0; i < 100; i++) {
            try {
                Thread.sleep(500);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
            textview.setText(String.valueOf(i)); // Kill your app
        }
    }).start();
}

(b)	AsyncTask (Most Recommended) :

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        Toolbar toolbar = (Toolbar) findViewById(R.id.toolbar);
        setSupportActionBar(toolbar);

        FloatingActionButton fab = (FloatingActionButton) findViewById(R.id.fab);
        fab.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                Snackbar.make(view, "Replace with your own action", Snackbar.LENGTH_LONG)
                        .setAction("Action", null).show();
            }
        });

        findViewById(R.id.BtnSubmit).setOnClickListener(this::click);
    }

    private void click(View view) {

         new MyTask().execute(0, 100 /* Params*/);
    }


    private void threadRun() {
        new Thread(() -> {

            TextView textview = (TextView) findViewById(R.id.TxtView);
            for (int i = 0; i < 100; i++) {
                try {
                    Thread.sleep(500);
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
                textview.setText(String.valueOf(i));
            }
        }).start();
    }

    @Override
    public boolean onCreateOptionsMenu(Menu menu) {
        // Inflate the menu; this adds items to the action bar if it is present.
        getMenuInflater().inflate(R.menu.menu_main, menu);
        return true;
    }

    @Override
    public boolean onOptionsItemSelected(MenuItem item) {
        // Handle action bar item clicks here. The action bar will
        // automatically handle clicks on the Home/Up button, so long
        // as you specify a parent activity in AndroidManifest.xml.
        int id = item.getItemId();

        //noinspection SimplifiableIfStatement
        if (id == R.id.action_settings) {
            return true;
        }

        return super.onOptionsItemSelected(item);
    }

    // private class MyTask extends AsyncTask<Params, Progress, Result>
    // AsyncTask is a generics i.e.AsyncTask<Void/Integer, Integer/float, Boolean/Integer>

    private class MyTask extends AsyncTask<Integer, Integer, Boolean> {

        private ProgressDialog progressDialog;

        @Override
        protected void onPreExecute() {
            super.onPreExecute();
            //This is Main/UI Thread
           progressDialog = ProgressDialog.show(MainActivity.this, "Counter", "I am counting...");
        }

        @Override
        protected Boolean/*Result*/ doInBackground(Integer... params /*Params from exeute method*/) {
            //This is Worker Thread
            for (int i = params[0]; i < params[1]; i++) {
                try {
                    Thread.sleep(500);
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }

                publishProgress(i /*Progress*/);
            }
            return true;
        }

        @Override
        protected void onPostExecute(Boolean aBoolean /*Result*/) {
            super.onPostExecute(aBoolean);
            //This is Main/UI Thread
            progressDialog.dismiss();
            if (aBoolean){
                Toast.makeText(MainActivity.this,"Process complete",Toast.LENGTH_SHORT).show();
            }
        }

        @Override
        protected void onProgressUpdate(Integer... values /*Progress*/) {
            super.onProgressUpdate(values);
            //This is Main/UI Thread

            ((TextView) findViewById(R.id.TxtView)).setText(String.valueOf(values[0]));
        }
    }
}

(c)	Handlers :
•	Internally Async task works on this basis only.
•	Here MainLooper refers to the Main/UI thread.
•	Handler calls the MainLooper for every iterations to update the view.

private void click(View view) {
    howHandlerWorks();
}

int i=0;
private void howHandlerWorks(){

    new Thread(()->{

        for (i =0; i<100; i++){
            try {
                Thread.sleep(500);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }

            new Handler(Looper.getMainLooper()).post(() ->
                    ((TextView)findViewById(R.id.TxtView)).setText(String.valueOf(i)));
        }
    }).start();
}

(d)	RX Java: 
•	Need to add below  two dependencies in build.gradle :
compile 'io.reactivex:rxandroid:1.2.1'
compile 'io.reactivex:rxjava:1.1.6'

•	Observable : 
•	Subscriber :  

(For details Refer : https://github.com/ReactiveX/RxAndroid )

private void click(View view){

    howRxJavaWorks();
}

private void howRxJavaWorks() {
/*
    counterObservable()
            .subscribeOn(Schedulers.newThread())
            .observeOn(AndroidSchedulers.mainThread())
            .subscribe(new Subscriber<String>() {
                @Override
                public void onCompleted() {
                    Log.i("@RXJAVA","Completed");
                }

                @Override
                public void onError(Throwable e) {
                    Log.i("@RXJAVA","Error - " + e.toString());
                }

                @Override
                public void onNext(String s) {
                    ((TextView)findViewById(R.id.TxtView)).setText(s);
                }
            });

            */
    counterObservable()
            .subscribeOn(Schedulers.newThread())
            .observeOn(AndroidSchedulers.mainThread())
            .doOnCompleted(()-> Log.i("@RXJAVA","Completed"))
            .doOnNext(s -> ((TextView)findViewById(R.id.TxtView)).setText(s))
            .doOnError(e -> Log.i("@RXJAVA"," "+ e.toString()))
            .subscribe();
}

Observable<String> counterObservable(){

   /* return Observable.create(new Observable.OnSubscribe<String>() {
        @Override
        public void call(Subscriber<? super String> subscriber) {

        }
    });  */

        return Observable.create(subscriber ->{

            for (int i=1; i<100; i++){
                try {
                    Thread.sleep(500);
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }

                subscriber.onNext(""+i);
            }

            subscriber.onCompleted();
        });
}

5.	Web Services :

 

•	App will Access Endpoints i.e. logical URLs for the services.
•	REST : Representational State Transfer

(a)	JSon – Java Script Object Notation
•	JSon is a key value pairs like hash map
•	It consists json objects, json array (of json objects)
•	It is used for data exchange/ transfer formats

e.g.
 

(b)	JSon Parsing with object API : (Not recommended as it’s cumbersome)
•	new module , new assets folder + new file i.e. json file
•	
 
public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        
	parseUsingJsonObjectApi(readJsonFromAssets());
}

private String readJsonFromAssets(){

    StringBuilder builder = new StringBuilder();

    try {
        InputStream inputStream = getAssets().open("my.json");
        while(true){
            int ch = inputStream.read();
            if (ch == -1) break;
            else builder.append((char)ch);
        }
    } catch (Exception e) {
        e.printStackTrace();
    }

    return builder.toString();
}
private void parseUsingJsonObjectApi(String json){
    StringBuilder builder = new StringBuilder();

    try {
        JSONObject rootObject = new JSONObject(json);
        String name = rootObject.getString("Name");
        String os = rootObject.getString("OS");
        double version = rootObject.getDouble("Ver");
        boolean isUpdateAva = rootObject.getBoolean("IsUpdateAva");
        builder.append("\n Name ").append(name);
        builder.append("\n OS ").append(os);
        builder.append("\n Version ").append(version);
        builder.append("\n IsUpdateAva ").append(isUpdateAva);

        JSONObject innerObject = rootObject.getJSONObject("AllVersions");
        double base = innerObject.getDouble("Base");
        double cupCake = innerObject.getDouble("cupCake");
        builder.append("\n Base ").append(base);
        builder.append("\n CupCake ").append(cupCake);

        JSONArray devices = rootObject.getJSONArray("devices");

        for (int i=0; i<devices.length(); i++){

            JSONObject arrayObject = devices.getJSONObject(i);
            String mobile = arrayObject.getString("mobile");
            int cost = arrayObject.getInt("cost");
            builder.append("\n Mobile ").append(mobile);
            builder.append("\n Cost ").append(cost);
        }

        Log.i("@JSONPARSING",builder.toString());

    } catch (JSONException e) {
        e.printStackTrace();
    }

}
}


(c)	JSon Parsing with Gson : 
•	Gson is a mapper tool. 
•	 Jackson is also the other mapper tool but we prefers Gson as it goes very well with Volley.
•	Gson to Json and Json to Gson conversion are fundamental properties of any mapper tool.
•	(new module , new assets folder + new file i.e. json file)
•	User need to have below dependency in build.gradle
compile group: 'com.google.code.gson',name :'gson',version:'2.8.0'

•	(new package “dto” , new classes as per your Json)
•	Dto : Data Transfer Objects  consists of all the mapping classes for json with one main/root class.
•	Set attributes in the mapping clsses as per the keys of your json object.
•	We can also convert json to object and object to json as well.

 


public class My {

    private String Name;
    private String OS;
    private double Ver;
    private boolean IsUpdateAva;
    private Versions AllVersions;
    private ArrayList<Devices> devices;

    public String getName() {
        return Name;
    }

    public void setName(String name) {
        Name = name;
    }

    public String getOS() {
        return OS;
    }

    public void setOS(String OS) {
        this.OS = OS;
    }

    public double getVer() {
        return Ver;
    }

    public void setVer(double ver) {
        Ver = ver;
    }

    public boolean isUpdateAva() {
        return IsUpdateAva;
    }

    public void setUpdateAva(boolean updateAva) {
        IsUpdateAva = updateAva;
    }

    public Versions getAllVersions() {
        return AllVersions;
    }

    public void setAllVersions(Versions allVersions) {
        AllVersions = allVersions;
    }

    public ArrayList<Devices> getDevices() {
        return devices;
    }

    public void setDevices(ArrayList<Devices> devices) {
        this.devices = devices;
    }

    @Override
    public String toString() {
        return "My{" +
                "Name='" + Name + '\'' +
                ", OS='" + OS + '\'' +
                ", Ver=" + Ver +
                ", IsUpdateAva=" + IsUpdateAva +
                ", AllVersions=" + AllVersions +
                ", devices=" + devices +
                '}';
    }
}
------------------------------------
public class Devices {

    private String mobile;
    private int cost;


    public String getMobile() {
        return mobile;
    }

    public void setMobile(String mobile) {
        this.mobile = mobile;
    }

    public int getCost() {
        return cost;
    }

    public void setCost(int cost) {
        this.cost = cost;
    }
}
--------------------------------
public class Versions {

private String Base;
private String cupCake;

    public String getBase() {
        return Base;
    }

    public void setBase(String base) {
        Base = base;
    }

    public String getCupCake() {
        return cupCake;
    }

    public void setCupCake(String cupCake) {
        this.cupCake = cupCake;
    }
}
-------------
public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        findViewById(R.id.Button).setOnClickListener(this::click);
    }

    private void click(View view) {
        parseUsingGson(readJsonFromAssets());
        convertObjectToJson();
    }


    private String readJsonFromAssets(){

        StringBuilder builder = new StringBuilder();

        try {
            InputStream inputStream = getAssets().open("my.json");
            while(true){
                int ch = inputStream.read();
                if (ch == -1) break;
                else builder.append((char)ch);
            }
        } catch (Exception e) {
            e.printStackTrace();
        }

        return builder.toString();
    }

    private void parseUsingGson(String json) {

        Gson gson = new Gson();
        My my = gson.fromJson(json,My.class);
        Log.i("@MasterBlaster","Gson - " + my);
    }

    private void convertObjectToJson() {
        Gson gson = new Gson();

        My myConvert = new My();
        myConvert.setName("MasterBlaster");
        myConvert.setOS("Android");
        myConvert.setVer(7.0);
        myConvert.setUpdateAva(true);

        Versions versonsConvert = new Versions();
        versonsConvert.setBase("Master");
        versonsConvert.setCupCake("Blaster");
        myConvert.setAllVersions(versonsConvert);

        ArrayList<Devices> devicesConvert = new ArrayList<>();
        Devices d1 = new Devices();
        d1.setMobile("Motorola");
        d1.setCost(7000);
        myConvert.setDevices(devicesConvert);

        String newJson = gson.toJson(myConvert);
        Log.i("@MasterBlaster","Converted Json - " + newJson);
    }
}

(d)	Webservices using Volley:
•	User need to have below dependency in build.gradle.
compile 'com.mcxiaoke.volley:library:1.0.19'

•	User need to add Internet Permission in manifest.
•	For Webservices of testing refer :
https://github.com/toddmotto/public-apis#art--design
Myjson.com
http://api.icndb.com/jokes/random/3

•	For get and post , refer :
	https://reqres.in/

•	For Json validation , refer :
•	Jsonlint.com
•	In Volley, there will be only one Request queue per app.
 

 
 

public class SingletonRequestQueue {
    private static RequestQueue requestQueue;

    public static RequestQueue myQueue(Context context){
        if (requestQueue == null)  requestQueue = Volley.newRequestQueue(context);
        return requestQueue;
    }
}
-----------------------------------
public class Joke {

    private String type;
    private ArrayList<JokeInfo> value;

    public String getType() {
        return type;
    }

    public void setType(String type) {
        this.type = type;
    }

    public ArrayList<JokeInfo> getValue() {
        return value;
    }

    public void setValue(ArrayList<JokeInfo> value) {
        this.value = value;
    }
}
-------------------------
public class JokeInfo {

    private String id;
    private String joke;
    private ArrayList<String> categories;

    public String getId() {
        return id;
    }

    public void setId(String id) {
        this.id = id;
    }

    public String getJoke() {
        return joke;
    }

    public void setJoke(String joke) {
        this.joke = joke;
    }

    public ArrayList<String> getCategories() {
        return categories;
    }

    public void setCategories(ArrayList<String> categories) {
        this.categories = categories;
    }

}
----------------
public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
                
        findViewById(R.id.ButtonGet).setOnClickListener(this :: click);
        findViewById(R.id.ButtonPost).setOnClickListener(this :: click);
    }

    private void click(View view) {
        if (view.getId()== R.id.ButtonGet) get();
        else post();
    }

    private void get() {
        //You can show Progress Dialog here..
        SingletonRequestQueue.myQueue(this)
                .add( new StringRequest("http://api.icndb.com/jokes/random/3",
                        this::onJoke,
                        this::onJokeError));
    }

    private void onJokeError(VolleyError volleyError) {
        // You should dismiss Progress Dialog here..
        Log.i("@MasterBlaster","Volley Error - " + volleyError.toString());
    }

    private void onJoke(String s) {
        // You should dismiss Progress Dialog here..
        Log.i("@MasterBlaster","Json - " + s);

        Gson gson = new Gson();
        Joke joke = gson.fromJson(s,Joke.class);
        updateJokeList(joke);
    }

    private void updateJokeList(Joke joke){

        ArrayList<String> myJokes = new ArrayList<>();
        for (JokeInfo jokeInfo : joke.getValue()){
            myJokes.add(jokeInfo.getJoke());
        }

        ArrayAdapter<String> adapter = new ArrayAdapter<String>(this,android.R.layout.simple_list_item_1,myJokes);
        ((ListView)findViewById(R.id.ListViewJokes)).setAdapter(adapter);
    }

    private void post() {

        JSONObject jsonObject = new JSONObject();
        try {
            jsonObject.put("name","MasterBlaster");
            jsonObject.put("job","Project Manager");
        } catch (JSONException e) {
            e.printStackTrace();
        }

        SingletonRequestQueue.myQueue(this)
                .add(new JsonObjectRequest("https://reqres.in/api/users",jsonObject,
                        this::onPostSuccess,
                        this::onPostError));
    }

    private void onPostSuccess(JSONObject jsonObject) {
        Log.i("@MasterBlaster","Response - " + jsonObject.toString());
    }

    private void onPostError(VolleyError error){
        Log.i("@MasterBlaster","Error - " + error.toString());
    }


6.	Location Services/API :





7.	Wifi :
•	SSID : Service Set Identifier
•	BSSID : Basic Service Set Identifier
	
8.	Bluetooth :
ev-6.30-8.30-28-apr-16-android-bluetooth-chat
a.	
9.	Telephone API :
10.	Camera:
Video android-aug-4-6-16/camera/src/main/java/com/codekul/camera/MainActivity.java
11.	Sensors
12.	Material Ddesign Components :
a.	Bottom Navigation :
