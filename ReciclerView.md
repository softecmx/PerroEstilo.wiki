Agregar una clase del Objeto


public class ListElement {
    public String color;
    public String ciudad;
    public String status;
    public String nombre;

    public ListElement(String color,  String nombre,String ciudad, String status) {
        this.color = color;
        this.ciudad = ciudad;
        this.status = status;
        this.nombre = nombre;
    }


==================================================================

En el Main declarar lo siguiente


List<ListElement> elements;
    RecyclerView recyclerView;
    ListAdapter listAdapter;

Hacer una lista de los objetos y enviarlos al adapter


 elements=new ArrayList<>();
        elements.add(new ListElement("#FF5C05","Cocinar","9:10","Retrasado"));
        elements.add(new ListElement("#18FF05","Limpiar","9:45","En espera"));
        elements.add(new ListElement("#05A8FF","Estudiar","12:50","Pendiente"));
        elements.add(new ListElement("#AC05FF","Leer","16:20","Pendiente"));
        listAdapter=new ListAdapter(elements,root.getContext());
        recyclerView=root.findViewById(R.id.recViewFgmPorHacerLista);
        recyclerView.setHasFixedSize(true);
        recyclerView.setLayoutManager(new LinearLayoutManager(root.getContext()));
        recyclerView.setAdapter(listAdapter);


=================================================================
Hacer una clase Adapter


public class ListAdapter extends RecyclerView.Adapter<ListAdapter.ViewHolder> {
    private List<ListElement> mData;
    private LayoutInflater mInflater;
    private Context context;

    public ListAdapter(List<ListElement> itemList, Context context){
        this.mInflater=LayoutInflater.from(context);
        this.context=context;
        this.mData=itemList;
    }


    @Override
    public int getItemCount() {
        return mData.size();
    }

    @Override
    public ViewHolder onCreateViewHolder(ViewGroup parent, int viewType){
        View view=mInflater.inflate(R.layout.list_element,null);
        return new ViewHolder(view);
    }

    @Override
    public void onBindViewHolder(final ViewHolder holder, final int position){
        holder.bindData(mData.get(position));
    }

    public void setItems(List<ListElement> items){mData=items;}

    public class ViewHolder extends RecyclerView.ViewHolder{
        ImageView iconImage;
        TextView name, city,status;

        public ViewHolder(@NonNull View itemView) {
            super(itemView);
            iconImage=itemView.findViewById(R.id.iconImageView);
            name=itemView.findViewById(R.id.nameTextView);
            city=itemView.findViewById(R.id.cityTextView);
            status=itemView.findViewById(R.id.statusTextView);

        }
        void bindData(final ListElement item){
            iconImage.setColorFilter(Color.parseColor(item.getColor()), PorterDuff.Mode.SRC_IN);
            name.setText(item.getNombre());
            city.setText(item.getCiudad());
            status.setText(item.getStatus());
            iconImage.setOnClickListener(new View.OnClickListener() {
                @Override
                public void onClick(View view) {
                    Toast.makeText(context,"ID"+status.getText(),Toast.LENGTH_LONG).show();
                }
            });
        }
    }
}

===========================================================================

En el Layout XML
declarar el recicler view

    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/recViewFgmPorHacerLista"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />


=============================================
Hacer un layout del item de la lista


<androidx.cardview.widget.CardView xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/cv"
    android:animateLayoutChanges="true"
    app:cardElevation="4dp"
    app:cardCornerRadius="20dp"
    app:cardUseCompatPadding="true"
    >
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:animateLayoutChanges="true"
        android:orientation="vertical">
        <RelativeLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:padding="6dp">
            <ImageView
                android:id="@+id/iconImageView"
                android:layout_width="70dp"
                android:layout_height="70dp"
                android:layout_alignParentStart="true"
                android:layout_centerVertical="true"
                android:paddingLeft="14dp"
                android:paddingRight="14dp"
                android:src="@drawable/ic_menu_camera"
                android:layout_alignParentLeft="true"/>
            <LinearLayout
                android:id="@+id/linearLayout1"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:orientation="vertical"
                android:layout_alignParentTop="true"
                android:layout_marginStart="4dp"
                android:layout_marginTop="2dp"
                android:layout_toEndOf="@+id/iconImageView"
                android:layout_marginLeft="4dp"
                android:layout_toRightOf="@+id/iconImageView"
                >
                <TextView
                    android:id="@+id/nameTextView"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:layout_marginBottom="2dp"
                    android:text="@string/txtSalir"
                    android:textColor="@android:color/black"
                    android:textSize="24sp"
                    android:textStyle="bold"/>
                <TextView
                    android:id="@+id/cityTextView"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:layout_marginBottom="2dp"
                    android:text="México"
                    android:textSize="18sp"/>
            </LinearLayout>

            <TextView
                android:id="@+id/statusTextView"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_alignParentEnd="true"
                android:layout_alignParentRight="true"
                android:layout_centerVertical="true"
                android:layout_marginEnd="6dp"
                android:layout_marginRight="6dp"
                android:text="Activo"
                android:textSize="20sp"
                android:textStyle="bold" />
        </RelativeLayout>

    </LinearLayout>

</androidx.cardview.widget.CardView>



