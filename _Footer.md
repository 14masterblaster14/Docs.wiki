ANDROID CHEAT SHEET
Index 
Android Software stack: 
 















A.	Layouts &Views :

A)	Views
a)	Select Views (Image,Text, Button) :

(1)	Text View :

<TextView					(TextView attributes)
android:text="Happy Birthday"
android:layout_width="150dp"
android:layout_height="150dp"
android:layout_width="wrap_content"
android:layout_height="wrap_content"
android:background= “@android:color/blue”
android:background= “#2196F3”		(color-palette)
android:textColor="#4689C8"
android:textStyle="bold" 
android:textSize=”14sp”
android:textAppearance="?android:textAppearanceLarge"         (Small/Medium/Large)
android:textAllCaps=”true”
/>

(2)	Image View :

<ImageView					(ImageView attributes)
android:src="@drawable/beach"
android:layout_width="wrap_content"
android:layout_height="wrap_content"
android:scaleType="center"
android:scaleType="centerCrop"
/>

(3)	Button View :











b)	Style Views (View Groups, Color, Font)
 

(1)	View Groups :


 



1.1	Linear Layout :

 
 

<LinearLayout
android:orientation=”vertical”	 		(vertical/horizontal)
android:layout_width="wrap_content"
android:layout_height="wrap_content"
>

<TextView	
android:text="Guest List"
android:layout_width="wrap_content"
android:layout_height="wrap_content"
android:layout_width="match_parent"
android:layout_height="match_parent"/>

<TextView	
android:text="Sachin"
android:layout_width="wrap_content"
android:layout_height="wrap_content"
android:layout_width="match_parent"
android:layout_height="match_parent"/>

</LinearLayout>

 

 
 
 
 
 
 
 
 

Toast : The temporary message window when you hoover the mouse over any particular object / menu. 
 
 

 
 


 

 



1.2	Relative Layout : (Relative Layout Parameter)

 
 
   

centerVertical/ centerHorizontal
By default all Childs will be top left corner placed.


 

   


c)	Position Views(Margin, Padding)

 
 
 
 


 
 
 



 

 
 



























Theme & Styles:

1.

 
 

2.
 

 

 

















Elevation & shadows:
 
 

 
Image :


 
   

Scrim :

 

 
 
  FAB (floating Action Button) : 

 
 
 
 
Note : Normal = 56 dps , end = right end



Manual shadow creation and effect creation:
 
 




Transition :
 
Note :- Transition timings ~ 300 ms

 
Interpolation:

 

  
 
 
 




 

Note: margin > line spacing

Adaptive design:-

 
 
 
 
 
Implementing adaptive layout

 
 
 
 

e.g.
  

Development of new App :

 

Resources:
 


 




B.	UI CONTROLS -1:

public class MainActivity extends AppCompatActivity {
    String edittextinput;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        
        // My Code starts here -->>


        findViewById(R.id.Btn).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {

                EditText editText = (EditText) findViewById(R.id.EdtTxt);
                edittextinput = editText.getText().toString();
                //OR
                // edittextinput = String.valueOf(editText.getText());
                Log.v("@UIControl", "edittextinput :" + edittextinput);

                TextView textView = (TextView) findViewById(R.id.TxtView);
                textView.setText(edittextinput);
            }
        });

        AutoCompleteTextView autoCompleteTextView = (AutoCompleteTextView) findViewById(R.id.AutoTxtView);
        ArrayList<String> sex = new ArrayList<>();
        sex.add("MALE");
        sex.add("FEMALE");
        sex.add("OTHERS");
        ArrayAdapter adapter = new ArrayAdapter(this, android.R.layout.simple_dropdown_item_1line, sex);
        autoCompleteTextView.setAdapter(adapter);
        autoCompleteTextView.setThreshold(1);
        String Selection = String.valueOf(autoCompleteTextView.getListSelection());

        Log.v("@UIControl", "AutoCompleteTextView Selection :" + Selection);

        findViewById(R.id.ImgBtn).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {

                ImageView imageView = (ImageView) findViewById(R.id.ImgView);

                /*
                    if(imageView.getId() == R.drawable.image)
                    {

                    }else{

                    }
                */
                imageView.setImageResource(R.drawable.tweety);
            }
        });

        ((RadioButton) findViewById(R.id.RadioBtn1)).setOnCheckedChangeListener(new CompoundButton.OnCheckedChangeListener() {
            @Override
            public void onCheckedChanged(CompoundButton buttonView, boolean isChecked) {
                if (isChecked) {
                    Log.v("@UIControl", "Radiobutton1 is: ON ");

                } else {
                    Log.v("@UIControl", "Radiobutton1 : OFF ");
                }
            }
        });
        ((Switch) findViewById(R.id.Switch)).setOnCheckedChangeListener(new CompoundButton.OnCheckedChangeListener() {
            @Override
            public void onCheckedChanged(CompoundButton buttonView, boolean isChecked) {
                if (isChecked) {
                    Log.v("@UIControl", "Switch is: ON ");
                    findViewById(R.id.TxtViewHdr).setBackgroundColor(100);
                } else {
                    Log.v("@UIControl", "Switch is : OFF ");
                    findViewById(R.id.TxtViewHdr).setBackgroundColor(Color.RED);
                }
            }
        });

        CheckBox checkbox = (CheckBox) findViewById(R.id.CheckBox);
        checkbox.setOnCheckedChangeListener(new CompoundButton.OnCheckedChangeListener() {
            @Override
            public void onCheckedChanged(CompoundButton buttonView, boolean isChecked) {
                if (isChecked) {
                    Log.v("@UIControl", "Checkbox is : Checked ");
                } else {
                    Log.v("@UIControl", "Checkbox is : UnChecked ");
                }
            }
        });

        RatingBar ratingBar = (RatingBar) findViewById(R.id.RtngBar);
        ratingBar.setOnRatingBarChangeListener(new RatingBar.OnRatingBarChangeListener() {
            @Override
            public void onRatingChanged(RatingBar ratingBar, float rating, boolean fromUser) {
               Log.v("@UIControl", "Current Rating is :" + rating);

                ((TextView) findViewById(R.id.TxtView)).setText("Current Rating is " + String.valueOf(rating));
            }
        });

        // My Code Ends here -->>
    }

    
}

UI CONTROLS -2:

public class MainActivity extends AppCompatActivity {

    private int year, month, day, hours, minutes, am_pm;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        NumberPicker numberPicker = (NumberPicker) findViewById(R.id.NoPicker);
        numberPicker.setMinValue(1);
        numberPicker.setMaxValue(9);
        numberPicker.setWrapSelectorWheel(false);
        numberPicker.setOnValueChangedListener(new NumberPicker.OnValueChangeListener() {
            @Override
            public void onValueChange(NumberPicker picker, int oldVal, int newVal) {

                Log.v("@UIControl", " NumberPicker Old Value :" + oldVal);
                Log.v("@UIControl", " NumberPicker New Value :" + newVal);
                Log.v("@UIControl", " Selected Value :" + newVal);
            }
        });

        setCurrentDateOnView();

        DatePicker datePicker2 = (DatePicker) findViewById(R.id.DtPicker);

        setCurrentTimeOnView();

        TimePicker timePicker2 = (TimePicker) findViewById(R.id.TmPicker);
        timePicker2.setOnTimeChangedListener(new TimePicker.OnTimeChangedListener() {

            @Override
            public void onTimeChanged(TimePicker view, int hourOfDay, int minute) {

                Log.v("@UIControl", " TimePicker Selected Hour Value :" + hourOfDay);
                Log.v("@UIControl", " TimePicker Selected Minutes Value :" + minute);
            }
        });

    }

    public void setCurrentDateOnView() {
        Calendar calendar = Calendar.getInstance();
        year = calendar.get(Calendar.YEAR);
        month = calendar.get(Calendar.MONTH);
        day = calendar.get(Calendar.DAY_OF_MONTH);

        Log.v("@UIControl", " DatePicker Default Year Value :" + year);
        Log.v("@UIControl", " DatePicker Default Month Value :" + month);
        Log.v("@UIControl", " DatePicker Default Day Value :" + day);

        DatePicker datePicker1 = (DatePicker) findViewById(R.id.DtPicker);
    }

    public void setCurrentTimeOnView() {

        Calendar calendar = Calendar.getInstance();
        hours = calendar.get(Calendar.HOUR_OF_DAY);
        minutes = calendar.get(Calendar.MINUTE);
        am_pm = calendar.get(Calendar.AM_PM);

        Log.v("@UIControl", " TimePicker Default Hour Value :" + hours);
        Log.v("@UIControl", " TimePicker Default Minutes Value :" + minutes);
        Log.v("@UIControl", " TimePicker Default AmPm Value :" + am_pm);

        TimePicker timePicker1 = (TimePicker) findViewById(R.id.TmPicker);
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
            timePicker1.setHour(hours);
            timePicker1.setMinute(minutes);

        }

    }
}

UI CONTROLS -3:

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

    }

    /*----------------  Way 1 ---------------------------------- */
    
    public void Submit(View view) {

        EditText EdtTxt = (EditText) findViewById(R.id.Edt_Txt);
        TextView TxtUpper = (TextView) findViewById(R.id.Txt_Upper);

        String name = String.valueOf(EdtTxt.getText());
        Log.v("XmlAccessJava", "GetName :" + name);
        TxtUpper.setText(name.toUpperCase());

    }

    public void Revert(View view) {
        EditText EdtTxt = (EditText) findViewById(R.id.Edt_Txt);
        TextView TxtVew = (TextView) findViewById(R.id.Txt_Lower);

        String name = EdtTxt.getText().toString();
        Log.v("XmlAccessJava", "GetName :" + name);
        TxtVew.setText(name.toLowerCase());

    }

    public void Reset(View view) {
        EditText EdtTxt = (EditText) findViewById(R.id.Edt_Txt);
        TextView TxtUpper = (TextView) findViewById(R.id.Txt_Upper);
        TextView TxtLower = (TextView) findViewById(R.id.Txt_Lower);

        EdtTxt.setText("");
        TxtUpper.setText("");
        TxtLower.setText("");
        Log.v("XmlAccessJava", "Reset  : " + " EdtTxt = " + EdtTxt + "Txt_Upper =" + TxtUpper + "Txt_Lower =" + TxtLower);
    }


    /*----------------  Way 2 ---------------------------------- */

    
    private class Click implements View.OnClickListener {

        @Override
        public void onClick(View v) {

            TextView textUpper =
                    (TextView) findViewById(R.id.Txt_Upper);

            EditText edtTxt = // obj created by setContentView
                    (EditText) findViewById(R.id.Edt_Txt);

            if (v.getId() == R.id.Btn_Submit) {

                String name = edtTxt
                        .getText()
                        .toString();

                textUpper.setText(name.toUpperCase());
            } else {

                String name = edtTxt
                        .getText()
                        .toString();

                textUpper.setText(name.toLowerCase());
            }
        }
    }
    














C.	Adapter Views:

1)	Array Adapter :

  <ListView
        android:id="@+id/ListView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"></ListView>
</RelativeLayout>

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        useArrayAdapter();  
      /*  useCustomAdapter();  */


    }

    private void useArrayAdapter() {

        ArrayList<String> dataset = new ArrayList<>();

        dataset.add("America");
        dataset.add("Bangladesh");
        dataset.add("Canada");
        dataset.add("Denmark");
        dataset.add("England");

        ListView listview = (ListView) findViewById(R.id.ListView);

        ArrayAdapter<String> adapter = new ArrayAdapter(this, android.R.layout.simple_list_item_1, dataset);

        listview.setAdapter(adapter);
    }
}

2)	Custom Adapter:

<ImageView
        android:id="@+id/ImgViewItem"
        android:layout_width="0dp"
        android:layout_height="42dp"
        android:layout_weight="0.5" />

    <TextView
        android:id="@+id/TxtViewItem"
        android:layout_width="0dp"
        android:layout_height="42dp"
        android:layout_weight="0.5"
        android:gravity="center"/>
</LinearLayout>

public class MyItems {  //POJO new class file

    private long itemID;
    private int imageID;
    private String textName;

    public long getItemID() {
        return itemID;
    }

    public void setItemID(long itemID) {
        this.itemID = itemID;
    }

    public int getImageID() {
        return imageID;
    }

    public void setImageID(int imageID) {
        this.imageID = imageID;
    }

    public String getTextName() {
        return textName;
    }

    public void setTextName(String textName) {
        this.textName = textName;
    }
}


public class MyAdapter extends BaseAdapter {   // new class file

    private Context context;
    private LayoutInflater inflater;
    private ArrayList<MyItems> dataset;

    public MyAdapter(Context context, ArrayList<MyItems> dataset) {

        this.context = context;
        this.dataset = dataset;
        inflater = (LayoutInflater) context.getSystemService(Context.LAYOUT_INFLATER_SERVICE);

    }

    /*  Alt Ent : getCount, getItem, getItemId, getView are auto generated methods
        ToDo : write bodies for this methods                        */

    @Override
    public int getCount() {
        return dataset.size();
    }

    @Override
    public Object getItem(int position) {
        return dataset.get(position);
    }

    @Override
    public long getItemId(int position) {
        return dataset.get(position).getItemID();
    }

    @Override
    public View getView(int position, View convertView, ViewGroup parent) {
    /*    return null; */

        final View view = inflater.inflate(R.layout.custom_items,
                null,
                false);
    /* null -->
    *   false -->        */
        ImageView image =
                (ImageView) view.findViewById(R.id.ImgViewItem);
        image.setImageResource(dataset
                .get(position)
                .getImageID());

        TextView text =
                (TextView) view.findViewById(R.id.TxtViewItem);
        text.setText(dataset
                .get(position)
                .getTextName());

        return view;

   }
}


public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

       /* useArrayAdapter(); */
       useCustomAdapter();
    }
private void useCustomAdapter() {

        ArrayList<MyItems> dataset = new ArrayList<>();

        MyItems item1 = new MyItems();
        item1.setItemID(1);
        item1.setImageID(R.drawable.teaser);
        item1.setTextName("America");
        dataset.add(item1);

        MyItems item2 = new MyItems();
        item2.setItemID(2);
        item2.setImageID(R.drawable.fight);
        item2.setTextName("Bangladesh");
        dataset.add(item2);

        MyItems item3 = new MyItems();
        item3.setItemID(3);
        item3.setImageID(R.mipmap.ic_launcher);
        item3.setTextName("China");
        dataset.add(item3);

        MyItems item4 = new MyItems();
        item4.setItemID(4);
        item4.setImageID(R.mipmap.image);
        item4.setTextName("Denmark");
        dataset.add(item4);

        MyAdapter adapter = new MyAdapter(this, dataset);

        ListView listview = (ListView) findViewById(R.id.ListView);

        listview.setAdapter(adapter);
    }


}

3)	Button Adapter:
4)	Grid View :


D.  Custom Views:












E. Animations :
 
<set xmlns:android="http://schemas.android.com/apk/res/android">
    <rotate
        android:duration="1000"
        android:fromDegrees="0"
        android:pivotX="50%"
        android:pivotY="50%"
        android:toDegrees="360"></rotate>

    <rotate
        android:duration="1000"
        android:fromDegrees="360"
        android:pivotX="50%"
        android:pivotY="50%"
        android:startOffset="1500"
        android:toDegrees="0"></rotate>
</set>

----------------------------------------------------------------------------------
<set xmlns:android="http://schemas.android.com/apk/res/android">

    <scale
        android:duration="700"
        android:fillAfter="false"
        android:fromXScale="1.0"
        android:fromYScale="1.0"
        android:interpolator="@android:anim/accelerate_decelerate_interpolator"
        android:pivotX="50%"
        android:pivotY="50%"
        android:toXScale="1.4"
        android:toYScale="0.6" />

    <set android:interpolator="@android:anim/decelerate_interpolator">
        <scale
            android:duration="400"
            android:fillBefore="false"
            android:fromXScale="1.4"
            android:fromYScale="0.6"
            android:pivotX="50%"
            android:pivotY="50%"
            android:startOffset="700"
            android:toXScale="0.0"
            android:toYScale="0.0" />
        <rotate
            android:duration="400"
            android:fromDegrees="0"
            android:pivotX="50%"
            android:pivotY="50%"
            android:startOffset="700"
            android:toDegrees="-45"
            android:toYScale="0.0" />
    </set>
</set>

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        findViewById(R.id.BtnRotate).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {

                animateView(R.anim.rotate);
            }
        });

        findViewById(R.id.BtnCustom).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                animateView(R.anim.custom);
            }
        });
    }

    private void animateView(int animation) {

        findViewById(R.id.ImgVw)
                .startAnimation(AnimationUtils
                        .loadAnimation(this, animation));

    }
}








F. Activity Life Cycle:
 
public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        showToast("onCreate");
    }

    protected void onRestart() {
        super.onRestart();
        showToast("onRestart");
    }

    protected void onStart() {
        super.onStart();
        showToast("onStart");
    }

    protected void onResume() {
        super.onResume();
        showToast("onResume");
    }

    protected void onPause() {
        super.onPause();
        showToast("onPause");
    }

    protected void onStop() {
        super.onStop();
        showToast("onStop");
    }

    protected void onDestroy() {
        super.onDestroy();
        showToast("onDestroy");
    }

    private void showToast(String msg) {

        Toast.makeText(this, msg, Toast.LENGTH_SHORT).show();
        Log.v("ActivityLifeCycle", msg);

    }
}











G. Handelling Run Time Changes:
 
public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        findViewById(R.id.BtnSubmit).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                TextView txtVw = (TextView) findViewById(R.id.TxtTime);
                txtVw.setText("" + new Date());
            }
        });

        showToast("onCreate");
    }
protected void onDestroy() {
        super.onDestroy();
        showToast("onDestroy");
    }

    @Override
    protected void onSaveInstanceState(Bundle outState) {
        super.onSaveInstanceState(outState);
        final TextView textView = (TextView) findViewById(R.id.TxtTime);
        outState.putString("key_my_data", textView.getText().toString());
    }

    protected void onRestoreInstanceState(Bundle savedInstanceState) {
        super.onRestoreInstanceState(savedInstanceState);

        if (savedInstanceState != null) {
            final TextView textView = (TextView) findViewById(R.id.TxtTime);
            String myData = savedInstanceState.getString("key_my_data");
            textView.setText(myData);
        }
    }

    public void showToast(String Msg) {

        Toast.makeText(this, Msg, Toast.LENGTH_SHORT).show();
    }
}
H.Handelling Run Time Changes by Own:
I. Fragments:
 


 Fragment1:
 
Content_main : 

<fragment xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/fragment"
    android:name="com.example.a101fragments1.MainActivityFragment"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    app:layout_behavior="@string/appbar_scrolling_view_behavior"
    tools:layout="@layout/fragment_main" />



Main Activity:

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


public void runFragmentTxn(int whichContainer, Fragment whichFragment) {

    FragmentManager manager = getSupportFragmentManager();
    FragmentTransaction txn = manager.beginTransaction();
    //txn.add(whichContainer,whichFragment);
    txn.replace(whichContainer, whichFragment);
    txn.commit();
}


        findViewById(R.id.Btn_Login).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {

                FragmentManager manager = getSupportFragmentManager();
                FragmentTransaction transaction = manager.beginTransaction();
                transaction.replace(R.id.fragment,new LoginFragment());
                transaction.commit();
            }
        });

       findViewById(R.id.Btn_Register).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {

                FragmentManager manager = getSupportFragmentManager();
                FragmentTransaction transaction = manager.beginTransaction();
                transaction.replace(R.id.fragment,new RegisterFragment());
                transaction.commit();
            }
        });
    }


Fragment_main : 

public class MainActivityFragment extends Fragment {

    public MainActivityFragment() {
    }

    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container,
                             Bundle savedInstanceState) {
       /* return inflater.inflate(R.layout.fragment_main, container, false); */
        final View rootview = inflater.inflate(R.layout.fragment_main, container, false);


rootview.findViewById(R.id.Btn_Login).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {

                MainActivity hostActivity = (MainActivity) getActivity();
                hostActivity.runFragmentTxn(R.id.frameContainer,
        						new LoginFragment());

            }
        });

       findViewById(R.id.Btn_Register).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {

                MainActivity hostActivity = (MainActivity) getActivity();
                hostActivity.runFragmentTxn(R.id.frameContainer, new egisterFragment());                
        						
            }
        });


         return rootview;

    }
}


Fragment_register : 

public class RegisterFragment extends Fragment {


    public RegisterFragment() {
        // Required empty public constructor
    }


    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container,
                             Bundle savedInstanceState) {
        // Inflate the layout for this fragment
        return inflater.inflate(R.layout.fragment_register, container, false);
    }

}

Fragment_login : 

public class LoginFragment extends Fragment {


    public LoginFragment() {
        // Required empty public constructor
    }


    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container,
                             Bundle savedInstanceState) {
        // Inflate the layout for this fragment
        return inflater.inflate(R.layout.fragment_login, container, false);
    }

}



Fragment2 :  In main activity loading two fragments i.e. My Fragment and Login/Register Fragment.

 
Content_main:
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/content_main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:paddingBottom="@dimen/activity_vertical_margin"
    android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    app:layout_behavior="@string/appbar_scrolling_view_behavior"
    tools:context="com.example.a102fragments2.MainActivity"
    tools:showIn="@layout/activity_main">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="My Activity!" />

    <fragment
        class="com.example.a102fragments2.MyFragment"   **
        android:layout_width="match_parent"
        android:layout_height="wrap_content"></fragment>

    <FrameLayout
        android:id="@+id/Frame_Container"		 ****
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="21dp"></FrameLayout>

</LinearLayout>



** Dedicated fragment which will load only MyFragment
**** FrameLayout can be used by any fragment at run time but can be used by only one fragment at a time. 

Main activity:
public class MainActivity extends AppCompatActivity {

    int fragID = 0;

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

        /* My code starts here ----> */

        findViewById(R.id.Btn_Login).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                runLoginFragTxn();
            }
        });

        findViewById(R.id.Btn_Register).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                runRegFragTxn();

            }
        });
private void runLoginFragTxn() {

    FragmentManager manager = getSupportFragmentManager();
    FragmentTransaction transaction = manager.beginTransaction();
    transaction.replace(R.id.Frame_Container, new LoginFragment());
    transaction.commit();
}

private void runRegFragTxn() {

    FragmentManager manager = getSupportFragmentManager();
    FragmentTransaction transaction = manager.beginTransaction();
    transaction.replace(R.id.Frame_Container, new RegisterFragment());
    transaction.commit();
}
}

My Fragment:
public class MyFragment extends Fragment {


    public MyFragment() {
        // Required empty public constructor
    }


    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container,
                             Bundle savedInstanceState) {
        // Inflate the layout for this fragment
        return inflater.inflate(R.layout.fragment_my, container, false);
    }

}

Login Fragment:
public class LoginFragment extends Fragment {


    public LoginFragment() {
        // Required empty public constructor
    }


    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container,
                             Bundle savedInstanceState) {
        // Inflate the layout for this fragment
        return inflater.inflate(R.layout.fragment_login, container, false);
    }

}

Register Fragment:
public class RegisterFragment extends Fragment {


    public RegisterFragment() {
        // Required empty public constructor
    }


    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container,
                             Bundle savedInstanceState) {
        // Inflate the layout for this fragment
        return inflater.inflate(R.layout.fragment_register, container, false);
    }

}

Fragment3 :
 
<TextView
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Main Activity" />

<FrameLayout
    android:id="@+id/FrameContainer"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_centerInParent="true"></FrameLayout>

<FrameLayout
    android:id="@+id/FrameContainerBottom"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_alignParentBottom="true"></FrameLayout>



Main activity:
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

        runFragmentTransaction(R.id.FrameContainer, ImageFragment.getInstance(R.drawable.tweety));
        runFragmentTransaction(R.id.FrameContainerBottom, BottomFragment.getInstance());
    }

    public void runFragmentTransaction(int container, Fragment fragment) {

        FragmentManager manager = getSupportFragmentManager();
        FragmentTransaction transaction = manager.beginTransaction();
        transaction.replace(container, fragment);
        transaction.commit();
    }}

Image Fragment:
public class ImageFragment extends Fragment {

    public static final String KEY_MY_IMAGE = "myImage";

    public static ImageFragment getInstance(int image) {

        ImageFragment fragment = new ImageFragment();
        Bundle bundle = new Bundle();
        bundle.putInt(KEY_MY_IMAGE, image);
        fragment.setArguments(bundle);
        return fragment;

    }

    /*  --- Deafult Value ---

    public ImageFragment() {
        // Required empty public constructor
    }

    */

    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container,
                             Bundle savedInstanceState) {
        // Inflate the layout for this fragment
        // return inflater.inflate(R.layout.fragment_image, container, false);

        View rootView = inflater.inflate(R.layout.fragment_image, container, false);
        showTweety(rootView);
        return rootView;
    }


    public void showTweety(View rootView) {

        Bundle bundle = getArguments();

        if (bundle != null)

            ((ImageView) rootView.findViewById(R.id.imageView))
                    .setImageResource(bundle.getInt(KEY_MY_IMAGE));

    }
}

Bottom Fragment:
public class BottomFragment extends Fragment {

    public static BottomFragment getInstance() {

        BottomFragment fragment = new BottomFragment();
        return fragment;
    }

    /*
        public BottomFragment() {
            // Required empty public constructor
        }

    */
    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container,
                             Bundle savedInstanceState) {
        // Inflate the layout for this fragment
        // return inflater.inflate(R.layout.fragment_bottom, container, false);

        View rootView = inflater.inflate(R.layout.fragment_bottom, container, false);
        activateButtons(rootView);
        return rootView;
    }

    private void activateButtons(View rootView) {

        rootView.findViewById(R.id.Teaser).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                changeImage(R.drawable.teaser);
            }
        });

        rootView.findViewById(R.id.Fight).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                changeImage(R.drawable.fight);
            }
        });
    }

    private void changeImage(int image) {
        ((MainActivity) getActivity())
                .runFragmentTransaction(R.id.FrameContainer, ImageFragment.getInstance(image));
    }
}


















J. Toast Notification: 
public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        findViewById(R.id.BtnToast).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {

          /*      Toast toast = Toast.makeText(MainActivity.this,"This is a Toast",Toast.LENGTH_SHORT);
                toast.show(); */

               Toast.makeText(MainActivity.this, "Hi Dear, this is a toast", Toast.LENGTH_SHORT).show();

                            }
        });
    }
}


K.Snackbar:
Snackbar will try and find a parent view to hold Snackbar's view from the value given to view. Snackbar will walk up the view tree trying to find a suitable parent, which is defined as a CoordinatorLayout or the window decor's content view, whichever comes first.
Having a CoordinatorLayout in your view hierarchy allows Snackbar to enable certain features, such as swipe-to-dismiss and automatically moving of widgets like FloatingActionButton.
CoordinatorLayout is a super-powered FrameLayout.
CoordinatorLayout is intended for two primary use cases:
1.	As a top-level application decor or chrome layout
2.	As a container for a specific interaction with one or more child views

<android.support.design.widget.CoordinatorLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/coordinatorLayout"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:fitsSystemWindows="true"
    tools:context="com.example.a112snackbar.MainActivity">

    <android.support.design.widget.AppBarLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:theme="@style/AppTheme.AppBarOverlay">

        <android.support.v7.widget.Toolbar
            android:id="@+id/toolbar"
            android:layout_width="match_parent"
            android:layout_height="?attr/actionBarSize"
            android:background="?attr/colorPrimary"
            app:popupTheme="@style/AppTheme.PopupOverlay" />

    </android.support.design.widget.AppBarLayout>

    <include layout="@layout/content_main" />

    <android.support.design.widget.FloatingActionButton
        android:id="@+id/fab"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="bottom|end"
        android:layout_margin="@dimen/fab_margin"
        app:srcCompat="@android:drawable/ic_dialog_email" />

</android.support.design.widget.CoordinatorLayout>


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

        // My code starts here --

        final CoordinatorLayout coordinatorLayout = (CoordinatorLayout) findViewById(R.id.coordinatorLayout);
        final CheckBox checkBox = (CheckBox) findViewById(R.id.checkBox);
        checkBox.setOnCheckedChangeListener(new CompoundButton.OnCheckedChangeListener() {
            @Override
            public void onCheckedChanged(CompoundButton buttonView, boolean isChecked) {

            }
        });

        checkBox.setOnCheckedChangeListener(new CompoundButton.OnCheckedChangeListener() {
            @Override
            public void onCheckedChanged(CompoundButton buttonView, boolean isChecked) {
                if (isChecked) {
                    Snackbar snackbar = Snackbar
                            .make(coordinatorLayout, "Checkbox is Checked", Snackbar.LENGTH_LONG)
                            .setAction("Undo", new View.OnClickListener() {
                                @Override
                                public void onClick(View v) {

                                    checkBox.setChecked(false);
                                    Snackbar snackbar1 = Snackbar
                                            .make(coordinatorLayout, "Checkbox is Unchecked", Snackbar.LENGTH_LONG);
                                    snackbar1.show();
                                }
                            });
                    // Changing Action message text color
                    snackbar.setActionTextColor(Color.BLUE);

                    // Changing snackbar background color
                    View snackbarView = snackbar.getView();
                    snackbarView.setBackgroundColor(Color.YELLOW);

                    // Changing snackbar message color
                    TextView textView = (TextView) snackbarView.findViewById(android.support.design.R.id.snackbar_text);
                    textView.setTextColor(Color.GREEN);
                    snackbar.show();
                }
            }
        });

        // My code ends here --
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
}

L. Statusbar Notification:
use two classes, NotificationManager, Notification
Notification consists of three : obligatory parameters: title text, content text and small icon image.
 
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.a12statusbarnotification">

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">
        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
        <activity android:name=".NotificationActivity"></activity>
    </application>

</manifest>

<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="16dp">

    <TextView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Hi,this is status bar notification window"/>

</RelativeLayout>


/* INCLUDE Notification activity in Manifest file */
public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        findViewById(R.id.Btn_Notify).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {

                showNotification();
            }
        });

    }

    private void showNotification() {

        Intent intent =
                new Intent(this, NotificationActivity.class);

        PendingIntent contentIntent =
                PendingIntent.getActivity(this,
                        1234,
                        intent,
                        PendingIntent.FLAG_UPDATE_CURRENT);

        NotificationCompat.Builder builder
                = (NotificationCompat.Builder) new NotificationCompat.Builder(this)
                .setContentTitle("Title")
                .setContentInfo("Info")
                .setContentText("Text")
                .setContentIntent(contentIntent)
                .setTicker("Ticker")
                .setDefaults(Notification.DEFAULT_ALL)
                .addAction(R.mipmap.ic_launcher, "Reply", contentIntent)
                .setSmallIcon(R.mipmap.ic_launcher);

        Notification notification = builder.build();
        NotificationManager manager =
                (NotificationManager) getSystemService(NOTIFICATION_SERVICE);
        manager.notify(1222, notification);

    }
}

public class NotificationActivity extends AppCompatActivity{

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.notification_main);
    }
}



M. Dialog Notification:
•	Types :    AlertDialog , DatePickerDialog, TimePickerDialog and custom
 
Main Activity
public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        findViewById(R.id.Btn_Alert).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {

                //Simple Dialog without fragment --> Not Recommended
                // showDialog();
                //Simple Dialog with fragment
                showDialog(MyDialogFragment.TAG_ALERT);

            }
        });

        findViewById(R.id.Btn_DatePicker).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                showDialog(MyDialogFragment.TAG_DATE_PICKER);
            }
        });

        findViewById(R.id.Btn_TimePicker).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                showDialog(MyDialogFragment.TAG_TIME_PICKER);
            }
        });

        findViewById(R.id.Btn_Progress).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                showDialog(MyDialogFragment.TAG_PROGRESS_DIALOG);
            }
        });

        findViewById(R.id.Btn_Custom).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                showDialog(MyDialogFragment.TAG_CUSTOM);
            }
        });


    }

    private void showDialog() //--> Not Recommended
    {
        AlertDialog.Builder builder = new AlertDialog.Builder(this);
        builder.setIcon(R.mipmap.ic_launcher)
                .setMessage("Simple Alert Dialog")
                .setTitle("Title");
        AlertDialog dialog = builder.create();
        dialog.show();
    } //--> Not Recommended

    private void showDialog(String tag) {

        MyDialogFragment myDialogFragment = new MyDialogFragment();
        myDialogFragment.show(getSupportFragmentManager(), tag);
    }

    private void showToast(String message) {
        Toast.makeText(this, message, Toast.LENGTH_SHORT).show();
    }
}
CustomDialog Fragment
public class MyDialogFragment extends DialogFragment {

    public static final String TAG_ALERT = "alert";
    public static final String TAG_DATE_PICKER = "datePicker";
    public static final String TAG_TIME_PICKER = "timePicker";
    public static final String TAG_PROGRESS_DIALOG = "progress";
    public static final String TAG_CUSTOM = "custom";

    /*
    public MyDialogFragment() {
        // Required empty public constructor
    }

    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container,
                             Bundle savedInstanceState) {
        // Inflate the layout for this fragment
        return inflater.inflate(R.layout.fragment_my_dialog, container, false);
    }
    */


    public Dialog onCreateDialog(Bundle savedInstanceState) {

        Dialog dialog = null;

        if (getTag().equals(TAG_ALERT))
            dialog = createAlertDialog();

        else if (getTag().equals(TAG_DATE_PICKER))
            dialog = createDatePickerDialog();

        else if (getTag().equals(TAG_TIME_PICKER))
            dialog = createTimePickerDialog();

        else if (getTag().equals(TAG_PROGRESS_DIALOG))
            dialog = createProgressDialog();

        else dialog = createCustomDialog();

        return dialog;


    }

    private AlertDialog createAlertDialog() {

        AlertDialog.Builder builder = new AlertDialog.Builder(getActivity())
                .setIcon(R.mipmap.ic_launcher)
                .setTitle("Alert Dialog")
                .setMessage("Message: This is Alert.")
                .setPositiveButton("Yes", new DialogInterface.OnClickListener() {
                    @Override
                    public void onClick(DialogInterface dialog, int which) {

                    }
                })
                .setNegativeButton("No", new DialogInterface.OnClickListener() {
                    @Override
                    public void onClick(DialogInterface dialog, int which) {

                    }
                });

        AlertDialog alertDialog = builder.create();

        return alertDialog;
    }

    private DatePickerDialog createDatePickerDialog() {

        DatePickerDialog datePickerDialog = new DatePickerDialog(getActivity(),
                new DatePickerDialog.OnDateSetListener() {
                    @Override
                    public void onDateSet(DatePicker view, int year, int monthOfYear, int dayOfMonth) {
                        showToast("" + dayOfMonth + "-" + (monthOfYear + 1) + "-" + year);
                    }
                }, 2016, 12, 21);
        return datePickerDialog;
    }

    private TimePickerDialog createTimePickerDialog() {

        TimePickerDialog timePickerDiaog = new TimePickerDialog(getActivity(), new TimePickerDialog.OnTimeSetListener() {
            @Override
            public void onTimeSet(TimePicker view, int hourOfDay, int minute) {
                showToast("" + hourOfDay + ":" + minute);
            }
        }, 12, 57, true);
        return timePickerDiaog;
    }
    //Android includes another dialog class called ProgressDialog that shows a dialog with a progress bar.
    // However, if you need to indicate loading or indeterminate progress, you should instead follow the
    // design guidelines for Progress & Activity and use a ProgressBar in your layout.

    private ProgressDialog createProgressDialog() {

        ProgressDialog progressDialog = new ProgressDialog(getActivity());
        progressDialog.setProgressStyle(ProgressDialog.STYLE_HORIZONTAL);
        progressDialog.setTitle("Title : Progress Bar");
        progressDialog.setMessage("Message : Hi");

        return progressDialog;
    }

    private AlertDialog createCustomDialog() {

        LayoutInflater inflator = getActivity().getLayoutInflater();

        final View myView = inflator.inflate(R.layout.fragment_my_dialog, null, false);
        AlertDialog.Builder builder = new AlertDialog.Builder(getActivity()).setView(myView);

        myView.findViewById(R.id.America).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                showToast("America");
            }
        });


        return builder.create();
    }

    private void showToast(String message) {
        Toast.makeText(getActivity(), message, Toast.LENGTH_SHORT).show();
    }
}





N. Assets & Resources:
Assets : 
•	Never have ids
•	Always have input stream i.e. byte data
•	Contains .txt,.mp3,.jpg files
Resources and Values :  Simple value resources
•	color
•	dimen
•	strings
•	styles
AAssetManager provides access to an application's raw assets by creating AAsset objects.
Theme : At App level
Style: At activity level
   
 
 
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:paddingBottom="@dimen/activity_vertical_margin"
    android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    tools:context="com.example.a14assetsresources.MainActivity">

    <TextView style="@style/simpleStyle" />

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Hello World!" />

    <EditText
        android:layout_width="match_parent"
        android:layout_height="wrap_content" />

    <Button
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="@string/Submit_Btn" />

    <TextView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:background="#ffee58" />

    <ListView
        android:layout_width="match_parent"
        android:layout_height="wrap_content">
        android:entries= "@arrays/Cities"/>
    </ListView>

</LinearLayout>

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        readAssets();
        String nameButton = getResources().getString(R.string.Submit_Btn);
        Log.i("@Assets&Resources", "Name of Button" + nameButton);

        int pureWhite = getResources().getColor(R.color.pureWhite); // Depricated method
        pureWhite = ContextCompat.getColor(this, R.color.pureWhite);

        String[] cities = getResources().getStringArray(R.array.Cities);
    }

    private void readAssets() {

        AssetManager manager = getAssets();
        try {
            InputStream is = manager.open("assets.txt");
            StringBuilder builder = new StringBuilder();

            while (true) {
                int ch = is.read();
                if (ch == -1) break;
                else builder.append((char) ch);
            }
            Log.i("@Assets&Resources", builder.toString());
        } catch (IOException e) {
            e.printStackTrace();
        }

    }
}
O. Interactivity Communication:
 
public class MainActivity extends AppCompatActivity {

    /*
    * 1. Simply starting new activity
    * 2. Sending data to new activity
    * 3. Getting data in new activity
    * 4. Throwing data back from new activity to previous activity
     */
    public static final String KEY_NEXT_COLOR = "color";
    public static final int REQ_NEXT_ID = 1234;

    /*------------------------ If Next Activity w/o any response collection ---------------------*/
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        findViewById(R.id.BtnNext).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {

                Intent intent = new Intent(MainActivity.this, NextActivity.class);

                // 1. Simply starting new activity
                //     startActivity(intent);


                // 2. Sending data to new activity
                RadioButton radioButton = (RadioButton) findViewById(R.id.RadioRed);
                Bundle bundle = new Bundle();
                bundle.putString(KEY_NEXT_COLOR, radioButton.isChecked() ? "Red" : "Green");

                intent.putExtras(bundle);
                //startActivity(intent);

                //4. Expecting the response from the next activity

                startActivityForResult(intent, REQ_NEXT_ID);

            }
        });
    }

    /*------------------------ If Next Activity with some response collection ---------------------*/

    protected void onActivityResult(int requestID, int resultID, Intent data) {

        super.onActivityResult(requestID, resultID, data);

        if (requestID == REQ_NEXT_ID) {

            if (resultID == RESULT_OK) {

                if (data != null) {

                    Bundle bundle = data.getExtras();
                    String color = bundle.getString(NextActivity.KEY_COLOR_MAIN);

                    if (!color.equals("none")) {

                        if (color.equals("Red")) {
                            findViewById(R.id.MainActLayout).setBackgroundColor(Color.RED);
                        } else {
                            findViewById(R.id.MainActLayout).setBackgroundColor(Color.GREEN);
                        }
                    }
                }
            }

        }
    }

}

public class NextActivity extends AppCompatActivity {

    public static final String KEY_COLOR_MAIN = "mainColor";

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_next);


        changeColor();

        findViewById(R.id.BtnBack).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {

        /*        processSimpleBack(); */
                processResponseBack();
            }
        });
    }

    private void changeColor() {

        Intent resposibleIntent = getIntent();
        Bundle bundle = resposibleIntent.getExtras();

        if (bundle != null) {

            String color = bundle.getString(MainActivity.KEY_NEXT_COLOR);

            if (color.equals("Red")) {

                findViewById(R.id.RelativeNext).setBackgroundColor(Color.RED);
            } else {
                findViewById(R.id.RelativeNext).setBackgroundColor(Color.GREEN);
            }

        }
    }

    private void processSimpleBack() {

       /* CheckBox checkBox = (CheckBox) findViewById(R.id.ChkboxChng); */

        Intent intent = new Intent(NextActivity.this, MainActivity.class);

        startActivity(intent);
    }

    private void processResponseBack() {

        CheckBox checkbox = (CheckBox) findViewById(R.id.ChkboxChng);

        Intent intent = new Intent();

        Bundle bundle = new Bundle();

        bundle.putString(KEY_COLOR_MAIN, checkbox.isChecked() ? getCurrentColor() : "none");

        intent.putExtras(bundle);

        setResult(RESULT_OK, intent);

        finish();

    }

    private String getCurrentColor() {

        String color = "none";

        Intent responsibleIntent = getIntent();
        Bundle bundle = responsibleIntent.getExtras();

        if (bundle != null) {

            color = bundle.getString(MainActivity.KEY_NEXT_COLOR);
        }

        return color;
    }
}


P. Intents & Filters:
•	Intent filters consist of : Action, Category and Data
•	Activity may or may not have the intent filters
•	Every activity can have multiple actions, multiple Category and multiple data
•	Every activity have one default category.So should be mentioned in the intent filter in manifest file.
•	When your intent filter tag has data then user need to include the data tag in the code.
•	Intent can have only one action,multiple category and one data.

 

<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.a16intentfilters">

    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.CALL_PHONE"/>

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">
        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <activity android:name=".NextActivity" >
            <intent-filter>
                <action android:name="android.intent.action.CALL"/>
                <action android:name="com.codekul.action.Common" />
                <category android:name="android.intent.category.DEFAULT" />
                <data android:scheme="http"/>
                <data android:scheme="tel"/>
            </intent-filter>
        </activity>

        <activity android:name=".OtherActivity" >
            <intent-filter>
            <action android:name="com.codekul.action.Common" />
            <action android:name="com.codekul.action.Other" />
            <action android:name="com.codekul.action.simple" />
            <category android:name="android.intent.category.DEFAULT" />
            </intent-filter>
        </activity>

        <activity android:name=".AnyOtherActivity">
            <intent-filter>
            <action android:name="com.codekul.action.Common" />
            <action android:name="com.codekul.action.AnyOther" />
            <action android:name="com.codekul.action.DIAL" />
            <category android:name="android.intent.category.DEFAULT" />
            </intent-filter>
        </activity>

    </application>

</manifest>

Next activity:
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/activity_next"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:paddingBottom="@dimen/activity_vertical_margin"
    android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    tools:context="com.example.a16intentfilters.NextActivity">
    
    <WebView
        android:id="@+id/webView"
        android:layout_width="70dp"
        android:layout_height="70dp">
    </WebView>

</RelativeLayout>
Main activity:
public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        findViewById(R.id.BtnNext).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                   check();
                //    openAllApps();
                //    dial();
                //    call();
            }
        });
    }

    private void check(){
        Intent intent = new Intent(); // Default Category
        intent.setAction("com.codekul.action.Common");
        intent.setData(Uri.parse("http://codekul.com")); //***
        startActivity(intent);
    }
    // Case 1 ( w/o "//***" statement) : It will fetch all three intent filters and gives the dialog
    //                                   "Complete action using" with "Just Once" or "Always" options.
    //Case 1 ( with "//***" statement) : It will open <activity android:name=".NextActivity" > as
    //                                   we have specified scheme here which is explicit identifier
    // "http://" is the scheme used here.

    private void openAllApps(){
        Intent intent = new Intent();
        intent.setAction(Intent.ACTION_MAIN);
        intent.addCategory(Intent.CATEGORY_LAUNCHER); //***
        startActivity(intent);
    }
    // It will fetch all the application (***which has launchers application) in ur phone and
    // gives the dialog "Complete action using" with "Just Once" or "Always" options.

    private void dial(){
        Intent intent = new Intent();
        intent.setAction(Intent.ACTION_DIAL);
        startActivity(intent);
    }
    // It will fetch the Any_other activity.
    private void call(){
        Intent intent = new Intent();
        intent.setAction(Intent.ACTION_CALL);
        intent.setData(Uri.parse("tel://9820857225"));
        startActivity(intent);
    }
    // It will fetch the Next activity.
    //"tel://" is the scheme used here.
}


Q. Broadcast Receivers:
•	Broadcast receivers are also called intent receivers.
•	Android fires the intents (i.e.broadcast) and we need to wright the intent filters in our code to receive these intents.
•	If you want that your app should receive the broadcast during your app is active/open then register the broadcast in the code. (Don’t include manifest file “Receiver” tag and receiver class as well)

public class MainActivity extends AppCompatActivity {

@Override

        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.activity_main);

            IntentFilter intentFilter = new IntentFilter();
            intentFilter.addAction(Intent.ACTION_AIRPLANE_MODE_CHANGED);
            registerReceiver(broadcastReceiver, intentFilter);
        }

    
	private BroadcastReceiver broadcastReceiver = new BroadcastReceiver() {
        @Override
        public void onReceive(Context context, Intent intent) {
            Log.i("@BroadcstReceivers", "Airplane mode changed" + intent.getBooleanExtra("state", false));

            if (intent.getBooleanExtra("state", false)) {
                //Enabled
                changeAirPlane(R.drawable.ic_airplanemode_active_black_24dp);
            } else {
                //Disabled
                changeAirPlane(R.drawable.ic_airplanemode_inactive_black_24dp);
            }
        }
        };

                private void changeAirPlane(int image) {
            ((ImageView) findViewById(R.id.imageAirPlane)).setImageResource(image);

        }

    }

•	If you include/register the broadcast receiver in the manifest file then your app will receive the broadcasts all the time i.e. irrespective of your app on or off, you app will receive the broadcast from app installation to uninstallation. (new  other  broadcast receiver (MyReceiver))
 

<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.a17broadcastreceivers">

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">
        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <receiver

            android:name=".MyReceiver"   
            android:enabled="true"      Receiver should instantiated by system.
            android:exported="true">     Should broadcast receiver can receive msg        
        					from source outside its app.	
	</receiver>

    </application>

</manifest>


Main Activity :

public class MainActivity extends AppCompatActivity {

    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        findViewById(R.id.BtnFireBroadcast).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {

                sendBroadcast(new Intent("android.intent.action.CUSTOM_RECEIVER"));
            }
        });

    }
}


MyReceiver :

public class MyReceiver extends BroadcastReceiver {
    public MyReceiver() {
    }

    @Override
    public void onReceive(Context context, Intent intent) {
        // TODO: This method is called when the BroadcastReceiver is receiving
        // an Intent broadcast.
        //throw new UnsupportedOperationException("Not yet implemented");
        Log.i("@BroadcastReceiver","Incoming Action -> " + intent.getAction());
        showToast(context,""+intent.getAction());
    }

    private void showToast(Context context, String msg){
        Toast.makeText(context, msg , Toast.LENGTH_SHORT).show();
    }
}










R. Android STORAGES : 
Types : 		
a)	Shared Preferences
b)	Internal Storage
c)	External Storage
d)	SQLite Databases
e)	Network Connection	
a) Shared Preferences :
•	It’s an interface.
•	Store private primitive data (Booleans,floats,ints,longs and strings) in key-value pairs.
•	It works in batch for commit.
•	Needs editor , an inner interface for writing and not for reading.
•	getSharedPreferences() : at your app level
•	getPreferences(): at activity level (Use this if you need only one preferences file for your Activity. Because this will be the only preferences file for your Activity)
•	The shared preferences always stored at :
/data/data/your-package-name/shared_prefs/<file_name>.xml

public class MainActivity extends AppCompatActivity {

    private static final String KEY_INT = "int" ;
    private static final String KEY_FLOAT = "float";
    private static final String KEY_LONG = "long";
    private static final String KEY_BOOLEAN = "boolean" ;
    private static final String KEY_STRING = "string";

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        findViewById(R.id.Save).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                saveToShrdPrefFile();
            }
        });

        findViewById(R.id.Show).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                readFrmShrdPrefFile();
            }
        });

    }

    private void saveToShrdPrefFile(){

        //SharedPreferences sharedPreference = getPreferences(MODE_PRIVATE);

        SharedPreferences sharedPreferences = getSharedPreferences("my_prefs",MODE_PRIVATE);
        SharedPreferences.Editor editor = sharedPreferences.edit();

        editor.putInt(KEY_INT,14);
        editor.putFloat(KEY_FLOAT,7.7f);
        editor.putLong(KEY_LONG, System.currentTimeMillis());
        editor.putBoolean(KEY_BOOLEAN,true);
        editor.putString(KEY_STRING,"MasterBlaster");

        editor.commit();

    }

    private void readFrmShrdPrefFile(){

        SharedPreferences sharedPreferences = getSharedPreferences("my_prefs",MODE_PRIVATE);
        StringBuilder stringBuilder = new StringBuilder();

        Integer sample_int = sharedPreferences.getInt(KEY_INT,-14);
        stringBuilder.append(sample_int).append(", ");
        Float sample_float = sharedPreferences.getFloat(KEY_FLOAT,7f);
        stringBuilder.append(sample_float).append(", ");
        Long sample_long = sharedPreferences.getLong(KEY_LONG,-1l);
        stringBuilder.append(sample_long).append(", ");
        Boolean sample_boolean = sharedPreferences.getBoolean(KEY_BOOLEAN,false);
        stringBuilder.append(sample_boolean).append(", ");
        String sample_string = sharedPreferences.getString(KEY_STRING,"Default");
        stringBuilder.append(sample_string).append(", ");

        ((TextView)findViewById(R.id.TxtView)).setText(stringBuilder.toString());

    }
}

b) Internal Storage (File Manipulation): 
•	Store private data on the device memory i.e. device internal storage.
•	This file is private to your app and cannot be accessed by other applications/user.
•	These file will be removed when user uninstalled the app.
•	located at :
Before icecreamsandwitch:
	/data/data/ your-package-name/files/
After icecreamsandwitch:
/data/user/0/your-package-name/files/
•	CacheDir -> /data/data/com.example.a19filemanipulation/cache
        
FilesDir -> /data/data/com.example.a19filemanipulation/files
        
Dir -> /data/data/com.example.a19filemanipulation/app_myFile.txt
•	Caching the files :
I.	getFilesDir() :  
Gets the absolute path to the filesystem directory where your  internal files are saved.
II.	getDir():
Creates (or opens an existing) directory within your internal storage space.
III.	deleteFile():
Deletes a file saved on the internal storage.
IV.	fileList():
Returns an array of files currently saved by your application.

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        findViewById(R.id.Btn_Save).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                writeToInternalStorage();
            }
        });

        findViewById(R.id.Btn_Display).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                readFromInternalStorage();
            }
        });

        findViewById(R.id.Btn_ShowImpMthd).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                importanatUtilityMethods();
            }
        });
    }
    private void writeToInternalStorage(){

        try {
            FileOutputStream fos = openFileOutput("myFile.txt",MODE_PRIVATE);
            fos.write("Welcome to Android Internal Storage".getBytes());
            fos.close();
            Log.i("@InternalStorage","File wrote successfully");
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
    private void readFromInternalStorage(){

        try {
            /*
            // Java Way :(It is acheived in android by "openFileInput" method
            File file = new File(getFilesDir(),"myFile.txt");
            FileInputStream fis = new FileInputStream(file);
            */
            //  Android Way :
            FileInputStream fis = openFileInput("myFile.txt");
            StringBuilder stringBuilder = new StringBuilder();
            while (true){
                int ch = fis.read();
                if (ch == -1) break;   //EOF
                else
                    stringBuilder.append((char)ch);
            }
            ((TextView)findViewById(R.id.TxtView)).setText(stringBuilder.toString());
            fis.close();
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    private void importanatUtilityMethods(){

        StringBuilder stringBuilder = new StringBuilder();
        String cache_Dir = getCacheDir().getAbsolutePath();
        String files_Dir = getFilesDir().getAbsolutePath();
        String get_Dir = getDir("myFile.txt",MODE_APPEND).getPath();
        stringBuilder.append("Cache Dir --> ").append(cache_Dir).append("\n")
                     .append("Files Dir --> ").append(files_Dir).append("\n")
                     .append("getDir --> ").append(get_Dir);

        ((TextView)findViewById(R.id.TxtView1)).setText(stringBuilder.toString());

        String[] fileNames = fileList();
        for (String fileName : fileNames) {
            ((TextView)findViewById(R.id.TxtView1)).append("\n" + fileName);
            Log.i("@InternalStorage","File Names - "+ fileName);
            //File Names - instant-run
            //File Names - myFile.txt
        }

        // deleteFile("mYFile.txt");
        Log.i("@InternalStorage","getCacheDir - "+ cache_Dir);
        //getCacheDir - /data/data/com.example.a19filemanipulation/cache
        Log.i("@InternalStorage","getFilesDir - "+ files_Dir);
        //getFilesDir - /data/data/com.example.a19filemanipulation/files
        Log.i("@InternalStorage","getDir - "+ get_Dir);
        //getDir - /data/data/com.example.a19filemanipulation/app_myFile.txt
    }

}
c) External Storage:
•	Store public data on the shared external storage.
•	It can be non removable internal storage.
•	Files saved to the external storage are world-readable and can be modified by the user when they enable USB mass storage to transfer files on a computer.
•	Two ways:
I.	Saving files that can be shared with other apps :
All applications can read and write files placed on the external storage and the user can remove them.
II.	Saving files that are app-private:

•	Developer need to add permission in manifest file. 
•	<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"
•	Developer need to check the availability of media before doing any operations.

•	Cache Dir --> 	/data/data/com.example.a191externalstorage/cache
•	Private files Dir --> /storage/emulated/0/Android/data/com.example.a191externalstorage/files/my
•	Public files Dir --> 	/storage/emulated/0/Download

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        importanatUtilityMethods();

        findViewById(R.id.Btn_Save_Public).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                writeToPublicExternalStorage();
            }
        });

        findViewById(R.id.Btn_Display_Public).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                readFromPublicExternalStorage();
            }
        });

        findViewById(R.id.Btn_Save_App_Private).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                writeToAppPrivateExternalStorage();
            }
        });

        findViewById(R.id.Btn_Display_App_Private).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                readFromAppPrivateExternalStorage();
            }
        });

    }


    private void writeToPublicExternalStorage() {
        if (isMediaOK()) {
            File file = new File(Environment
                    .getExternalStoragePublicDirectory(Environment.DIRECTORY_DOWNLOADS)
                    , "MyPublicExternalFile.txt");
            try {
                FileOutputStream fos = new FileOutputStream(file);
                fos.write("Welcome to the Public External Storage".getBytes());
                fos.close();
            } catch (Exception e) {
                e.printStackTrace();
            }
        } else showToast(getResources().getString(R.string.bad_media));
    }


    private void readFromPublicExternalStorage() {
        if (isMediaOK()) {
            File file = new File(Environment
                    .getExternalStoragePublicDirectory(Environment.DIRECTORY_DOWNLOADS)
                    , "MyPublicExternalFile.txt");
            try {
                FileInputStream fis = new FileInputStream(file);
                StringBuilder stringBuilder = new StringBuilder();

                while (true) {
                    int ch = fis.read();
                    if (ch == -1) break;
                    else
                        stringBuilder.append((char) ch);
                }
                fis.close();

                ((TextView) findViewById(R.id.TxtView1)).setText(stringBuilder.toString());
            } catch (Exception e) {
                e.printStackTrace();
            }
        } else showToast(getResources().getString(R.string.bad_media));
    }

    private void writeToAppPrivateExternalStorage() {
        if (isMediaOK()) {
            File file = new File(getExternalFilesDir(""), "MyAppPrivateExternalFile.txt");

            try {
                FileOutputStream fos = new FileOutputStream(file);
                fos.write("Welcome to the App Private External Storage".getBytes());
                fos.close();
            } catch (Exception e) {
                e.printStackTrace();
            }
        } else showToast(getResources().getString(R.string.bad_media));
    }

    private void readFromAppPrivateExternalStorage() {
        if (isMediaOK()) {
            File file = new File(getExternalFilesDir(""), "MyAppPrivateExternalFile.txt");
            try {
                FileInputStream fis = new FileInputStream(file);
                StringBuilder stringBuilder = new StringBuilder();

                while (true) {
                    int ch = fis.read();
                    if (ch == -1) break;
                    else
                        stringBuilder.append((char) ch);
                }
                fis.close();

                ((TextView) findViewById(R.id.TxtView2)).setText(stringBuilder.toString());
            } catch (Exception e) {
                e.printStackTrace();
            }
        } else showToast(getResources().getString(R.string.bad_media));
    }

    private void importanatUtilityMethods() {

        StringBuilder stringBuilder = new StringBuilder();
        String getCache_Dir = getCacheDir().getAbsolutePath();
        String getPrivatefiles_Dir = getExternalFilesDir("my").getAbsolutePath();
        String getPublicfiles_Dir = Environment
                .getExternalStoragePublicDirectory(Environment.DIRECTORY_DOWNLOADS).getAbsolutePath();
        stringBuilder.append("Cache Dir --> ").append(getCache_Dir).append("\n")
                .append("Private files Dir --> ").append(getPrivatefiles_Dir).append("\n")
                .append("Public files Dir --> ").append(getPublicfiles_Dir);

        ((TextView) findViewById(R.id.TxtView)).setText(stringBuilder.toString());

        Log.i("@ExternalStorage", "Cache Dir --> " + getCache_Dir);
        //  /data/data/com.example.a191externalstorage/cache
        Log.i("@ExternalStorage", "Private files Dir --> " + getPrivatefiles_Dir);
        //  /storage/emulated/0/Android/data/com.example.a191externalstorage/files/my
        Log.i("@ExternalStorage", "Public files Dir --> " + getPublicfiles_Dir);
        //  /storage/emulated/0/Download

    }

    private Boolean isMediaOK() {
        return Environment
                .getExternalStorageState()
                .equals(Environment.MEDIA_MOUNTED);
    }

    private void showToast(String msg) {
        Toast.makeText(this, msg, Toast.LENGTH_LONG).show();
    }
}

d) SQLite Databases:
•	( New  class  Dbhelper )
•	SQLite is a self-contained, high-reliability, embedded, full-featured, public-domain, SQL database engine. SQLite is the most used database engine in the world.
•	Store structured data in a private database.
•	SQLiteOpenHelper :
An abstract helper class to manage database creation and version management through below abstract subclasses :
onCreate(SQLiteDatabase), 
onUpgrade(SQLiteDatabase, int, int) and 
optionally onOpen(SQLiteDatabase)
•	The shared preferences always stored at :
/data/data/your-package-name/database/
 
DbHelper :
public class DbHelper extends SQLiteOpenHelper {

    public DbHelper(Context context, String name, SQLiteDatabase.CursorFactory factory, int version) {
        super(context, name, factory, version);
    }

    @Override
    public void onCreate(SQLiteDatabase db) {
        // This method will be called only once.
        db.execSQL("Create table UserTable (UserName text, RollNo number Primary key asc )");

    }

    @Override
    public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
        // This method will be called only if the "version" value is different in DbHelpers constructor .
    }
}


Main Activity :

public class MainActivity extends AppCompatActivity {

    private DbHelper dbHelper;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

         dbHelper = new DbHelper(this, "My.SqlDb", null, 1);
        /* My.SqlDb --> Unique DB name for your application*/

        findViewById(R.id.BtnInsert).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                insert();
            }
        });

        findViewById(R.id.BtnQuery).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
               querry();
            }
        });

        findViewById(R.id.BtnUpdt).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                update();
            }
        });

        findViewById(R.id.BtnDelete).setOnClickListener(new View.OnClickListener() {

            @Override
            public void onClick(View v) {
                delete();
            }
        });

        findViewById(R.id.BtnRawInsert).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                insertRawSQL();
            }
        });

        findViewById(R.id.BtnShowTbl1).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                displayAll();
            }
        });

        findViewById(R.id.BtnShowTbl2).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                selectRawSQL();
                    }
        });
    }

    private void insert(){

        SQLiteDatabase sqlDb = dbHelper.getWritableDatabase();

        String table = "UserTable";
        String nullColumnHack = null;
                /*nullColumnHack --> For empty row ,specify the column name which can consist of null value.
                                     Here null means every column should have some value i.e. necessary.*/
        ContentValues values = new ContentValues();  // column to value mapping i.e. Hashmap
        values.put("UserName", getUserName());
        values.put("RollNo", getRollNo());
        Log.i("@sqlite", "UserName :" + getUserName());
        Log.i("@sqlite", "RollNo :" + getRollNo());
        sqlDb.insert(table, nullColumnHack, values);

        sqlDb.close();
    }

    private void querry() {

        SQLiteDatabase sqlDb = dbHelper.getReadableDatabase();

        String table = "UserTable";
        String[] columns = {"UserName"};
                /* String[] columns = null; */
                /* columns --> columns to be return from query and displayed.
                               Null will return all columns.                    */

        String selection = "rollNo = ?";
                /* selection --> filter for which rows to return i.e. where clause
                                 Null will return all data i.e. Select *
                    e.g. String selection = "rollNo = ? and UserName = ? ";
                        Here both columns are in the where clause.              */

        String[] selectionArgs = {getRollNo()};
                /* selectionArgs --> It will replace the ? in selection clause.
                                    Null will return all data i.e. Select *
                    e.g. String[] selectionArgs = {getRollNo(), getUserName()};
                        Here values will be returned in the same sequence.      */

     // String[] selectionArgs = {""+getRollNo()};      IF column is an Integer
        String groupBy = null;
        String having = null;
        String orderBy = null;

        Cursor cursor = sqlDb.query(table, columns, selection, selectionArgs, groupBy, having, orderBy);

         // while (cursor.moveToNext())
        // Use when you are fetching more than 1 row.

            if (cursor.moveToNext()) {

                String userName = cursor.getString(0);
                    /*0--> Column index*/
                // String rollNo = cursor.getString(1);
                // OR
                //String rollNo = cursor.getString(cursor.getColumnIndex("RollNo"));

                //Integer rollNo = cursor.getInt(cursor.getColumnIndex("RollNo")); IF column is an Integer
                Log.i("@sqlite", "UserName : " + userName);
                // Log.i("sqlite", "RollNo : " + rollNo);

                ((EditText) findViewById(R.id.EdtUsrName)).setText(userName);
            }
            sqlDb.close();

    }

    private void update() {

        SQLiteDatabase sqlDb = dbHelper.getWritableDatabase();

        String table = "UserTable";
        ContentValues values = new ContentValues();
        values.put("UserName", getUserName());
        String whereClause = "RollNo = ? ";
        String[] whereArgs = {getRollNo()};
     // String[] whereArgs = {String.valueOf(getRollNo())};      IF column is an Integer
        sqlDb.update(table, values, whereClause, whereArgs);

        sqlDb.close();
    }

    private void delete(){

        SQLiteDatabase sqlDb = dbHelper.getWritableDatabase();

        String table = "UserTable";
        String whereClause = "RollNo = ?";
        String[] whereArgs = {getRollNo()};
     // String[] whereArgs = {String.valueOf(getRollNo())};      IF column is an Integer
        sqlDb.delete(table, whereClause, whereArgs);
        sqlDb.close();
    }

    private void displayAll(){

        SQLiteDatabase sqlDb = dbHelper.getReadableDatabase();

        String table = "UserTable";
                /* String[] columns = {"UserName"}; */
        String[] columns = null;
                /* columns --> columns to be return from query and displayed.
                               Null will return all columns.                    */

                /* String selection = "rollNo = ?"; */
        String selection = null;
                /* selection --> filter for which rows to return.
                 *               Null will return all data i.e. Select * */

                /* String[] selectionArgs = {getRollNo()}; */
        String[] selectionArgs = null;
                /* selectionArgs --> It will replace the $ in selection clause
                                    Null will return all data i.e. Select * */

        String groupBy = null;
        String having = null;
        String orderBy = "RollNo";
                /*  String orderBy = "RollNo Dsc"; */

        Cursor cursor = sqlDb.query(table, columns, selection, selectionArgs, groupBy, having, orderBy);

        ArrayList<String> dataset = new ArrayList<>();

        while (cursor.moveToNext()) {

            String userName = cursor.getString(0);
                    /*0--> Column index*/
                    /* int rollNo = cursor.getInt(cursor.getColumnIndex("RollNo")); */

            int rollno = cursor.getInt(1);

            Log.i("@sqlite", "UserName --> " + userName);
            Log.i("@sqlite", "RollNo --> " + rollno);

            dataset.add(userName + " --> " + rollno);
        }

        ArrayAdapter<String> adapter = new ArrayAdapter<String>(MainActivity.this, android.R.layout.simple_list_item_1, dataset);

        ((ListView) findViewById(R.id.ListView)).setAdapter(adapter);

        sqlDb.close();
    }

    private void selectRawSQL(){
        SQLiteDatabase sqlDb = dbHelper.getReadableDatabase();
        Cursor cursor = sqlDb.rawQuery("select * from UserTable",null);
        StringBuilder stringBuilder = new StringBuilder();
        while (cursor.moveToNext()){
            String userName = cursor.getString(cursor.getColumnIndex("UserName"));
            String rollNo   = cursor.getString(cursor.getColumnIndex("RollNo"));
         // int rollNo = cursor.getInt(cursor.getColumnIndex("RollNo")); IF column is an Integer
            Log.i("@sqlite", "User Name --> " + userName +"  " + "Roll No --> " + rollNo);
            stringBuilder.append("User : "+ userName).append(", RollNo : "+ rollNo).append("\n");
        }

        ((TextView)findViewById(R.id.TxtView)).setText(stringBuilder.toString());

        sqlDb.close();
    }

    private void insertRawSQL(){
        SQLiteDatabase sqlDb = dbHelper.getWritableDatabase();
        sqlDb.execSQL("Insert into UserTable values('RawAndroid',21)");
        sqlDb.close();
    }

    private String getUserName() {
        return ((EditText) findViewById(R.id.EdtUsrName))
                .getText()
                .toString();
    }

    private String getRollNo() {
        return ((EditText) findViewById(R.id.EdtRollNo))
                .getText()
                .toString();
    }

/*  If column value is an integer
    private Integer getRollNo() {
        return Integer.parseInt(((EditText) findViewById(R.id.EdtRollNo))
                .getText()
                .toString());
    }
*/

}
e) Network Connection:
•	Store data on the web with your own network server.	



S. Content Provider:
 
•	In addition to the SQLite DB.
•	Creation of content provider :
I.	(new other  content provider)
II.	

•	Usage of content provider :

E.g. Contact App :
•	Add permission tag in manifest file

<uses-permission android:name="android.permission.READ_CONTACTS"/>


T. Services :
•	It needs to declare in the manifest file.
•	It is the faceless component of the android which can perform long running operations in the background.
•	Service is a abstract class with IBinder only as an abstract class.
•	Types :
o	Scheduled <supports If your app targets Android 5.0 (API level 21)>
o	Started
o	Bound
•	 
•	Started: 
	( New  service service / service(Intent Service)  )

(a)	Normal  Services :
	It’s a background service which can run indefinitely even the component that started it is destroyed and does not return any a result to the caller.
	 It will stop automatically after completion of it’s job.
	 We can pause and resume it’s operation.

(b)	Intent Service : 
	Has onHandleIntent as an abstract class.
	It uses worker thread to handle all the start request.
	It’s a best option when if you don’t require that your service handle multiple requests simultaneously.
	It is for sequential request handelling.

 
Manifest:
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.a22service">

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">
        <activity
            android:name=".MainActivity"
            android:label="@string/app_name"
            android:theme="@style/AppTheme.NoActionBar">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <service
            android:name=".MyService"
            android:enabled="true"
            android:exported="true" />
        <service
            android:name=".MyIntentService"
            android:exported="false"></service>
    </application>

</manifest>

Main Activity:
findViewById(R.id.BtnPlay).setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        Intent intent = new Intent(MainActivity.this, MyService.class);
        startService(intent);
    }
});

findViewById(R.id.BtnStop).setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        Intent intent = new Intent(MainActivity.this, MyService.class);
        stopService(intent);
    }
});

findViewById(R.id.BtnPlay1).setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        Intent intent = new Intent(MainActivity.this,MyIntentService.class);
        startService(intent);
    }
});


MyService:

public class MyService extends Service {

    private MediaPlayer mediaPlayer;

    public MyService() {
    }

    @Override
    public void onCreate() {
        super.onCreate();
    }

    @Override
    public int onStartCommand(Intent intent, int flags, int startId) {

        mediaPlayer = MediaPlayer.create(this, R.raw.whistle);
        mediaPlayer.start();
        return START_NOT_STICKY;
        // START_NOT_STICKY --> Service will be terminated and not recreate again.
        //START_STICKY --> Service will be recreated on its own i.e. song will play again even if activity gets killed

        //    return super.onStartCommand(intent, flags, startId);
        }

    /*    @Override
        public int onStartCommand(Intent intent, int flags, int startId){

              mediaPlayer = new MediaPlayer();
              File file = new File(Environment.getExternalStoragePublicDirectory(Environment.DIRECTORY_MUSIC), "tu_Hai_Ki_Nahi_Whistle.mp3");


            try {
                mediaPlayer.setDataSource(file.getAbsolutePath());
                mediaPlayer.prepare();
                mediaPlayer.start();
            } catch (IOException e) {
                e.printStackTrace();
            }

            //return super.onStartCommand(intent, flags, startId);

            return START_NOT_STICKY;

        }
    */
    @Override
    public IBinder onBind(Intent intent) {
        // TODO: Return the communication channel to the service.
        // Mandatory method
        throw new UnsupportedOperationException("Not yet implemented");

        // return null;
    }

    @Override
    public void onDestroy() {
        mediaPlayer.stop();
        mediaPlayer.release();
        super.onDestroy();
    }
}

MyIntentService:

public class MyIntentService extends IntentService {
	    // TODO: Rename actions, choose action names that describe tasks that this
	    // IntentService can perform, e.g. ACTION_FETCH_NEW_ITEMS
	    private static final String ACTION_FOO = "com.codekul.service.action.FOO";
	    private static final String ACTION_BAZ = "com.codekul.service.action.BAZ";
	
	    // TODO: Rename parameters
	    private static final String EXTRA_PARAM1 = "com.codekul.service.extra.PARAM1";
	    private static final String EXTRA_PARAM2 = "com.codekul.service.extra.PARAM2";
	
	    public MyIntentService() {
	        super("MyIntentService");
	        setIntentRedelivery(true);  //Stores file current position in bundle
	    }
	
	
	    public static void startActionFoo(Context context, String param1, String param2) {
	        Intent intent = new Intent(context, MyIntentService.class);
	        intent.setAction(ACTION_FOO);
	        intent.putExtra(EXTRA_PARAM1, param1);
	        intent.putExtra(EXTRA_PARAM2, param2);
	        context.startService(intent);
	    }
	
	    public static void startActionBaz(Context context, String param1, String param2) {
	        Intent intent = new Intent(context, MyIntentService.class);
	        intent.setAction(ACTION_BAZ);
	        intent.putExtra(EXTRA_PARAM1, param1);
	        intent.putExtra(EXTRA_PARAM2, param2);
	        context.startService(intent);
	    }
	
	    @Override
	    protected void onHandleIntent(Intent intent) {
	        if (intent != null) {
	            final String action = intent.getAction();
	            if (ACTION_FOO.equals(action)) {
	                final String param1 = intent.getStringExtra(EXTRA_PARAM1);
	                final String param2 = intent.getStringExtra(EXTRA_PARAM2);
	                handleActionFoo(param1, param2);
	            } else if (ACTION_BAZ.equals(action)) {
	                final String param1 = intent.getStringExtra(EXTRA_PARAM1);
	                final String param2 = intent.getStringExtra(EXTRA_PARAM2);
	                handleActionBaz(param1, param2);
	            }
	        }
	    }
	
	    /**
	     * Handle action Foo in the provided background thread with the provided
	     * parameters.
	     */
	    private void handleActionFoo(String param1, String param2) {
	    }
	
	    /**
	     * Handle action Baz in the provided background thread with the provided
	     * parameters.
	     */
	    private void handleActionBaz(String param1, String param2) {
	    }
	}


•	Bound: 
o	It’s an interprocess communication i.e. IPC. 
o	It’s a client server interface that allows component to interact with the service.
o	AIDL : 








