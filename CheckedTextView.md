
En la actividad declarar 
    CheckedTextView ctvDibujar;

en el onCreateView()
 ctvDibujar=(CheckedTextView) view.findViewById(R.id.ctvDibujar);

y poner el siguiente metodo para chequear 

 ctvDibujar.setOnClickListener(new View.OnClickListener() {
                            @Override
                            public void onClick(View view) {
                                if(ctvDibujar.isChecked()){
                                    ctvDibujar.setChecked(false);
                                }else{
                                    ctvDibujar.setChecked(true);
                                }
                            }
});
En el layout XML

 <CheckedTextView
            android:id="@+id/ctvDibujar"
            android:checkMark="?android:attr/listChoiceIndicatorMultiple"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Dibujar"
            android:gravity="center"
            android:padding="10dp"
            android:drawableLeft="@drawable/ic_baseline_settings_accessibility_24"/>


                        