# -javakoding-dari-ArrayList-ke-LinkedList
import java.util.LinkedList;

public static void main(String[] args) {
    LinkedList <String> students = new LinkedList<String>();
//Membuat dari arrayList ke Linked list 
    students.addFirst("Fadli");
    //Kita bisa menambahkan fadli paling depan
    students.addFirst("udin");
    students.addFirst("jamal");
    students.addFirst("yusuf");
    students.addFirst("yudin");
    //kita bisa menambahkan yudin paling belakang

    System.out.println("untuk mengambil data depan");
    System.out.println(students.getFirst());
    //untuk mengambil indeks pertama yaitu fadli
    System.out.println("untuk mengambil data belakang");
    System.out.println(students.getLast());
    //untuk mengambil indeks terakhhir yaitu yudin
    System.out.println("untuk mengambil data indeks 2");
    System.out.println(students.get(2));
    //untuk mengambil indeks 2 yaitu jamal 
    System.out.println("jumlah data dari LinkedList");
    System.out.println(students.size());
    //jumlah data dari LinkedList yaitu 5

    System.out.println();
    System.out.println("menampilkan semua data dari LinkedList");
    for (String name:students) {
        //foreach in JAVA 
        System.out.println(name);      
    }
    System.out.println();
    System.out.println("menghapus data dari LinkedList");
    students.remove(3);
    //menghapus yusuf, dan yudin akan menggantikan indeksnya

    System.out.println();
    System.out.println("menampilkan semua data LinkedList");
    for (String name:students) {
        //foreach in JAVA
        System.out.println(name);      
    }
    System.out.println();
    System.out.println("mengganti data dari LinkedList");
    students.set(3,"ahmad");
    //mengganti yudin menjadi ahmad

    System.out.println();
    System.out.println("menampilkan semua data dari LinkedList");
    for (String name:students) {
        //foreach in JAVA
        System.out.println(name);      
    }
    System.out.println();
    System.out.println("menghapus semua data dari LinkedList");
    students.clear();
    //membersihkan semua data di LinkedList
    System.out.println(students.size());
}
