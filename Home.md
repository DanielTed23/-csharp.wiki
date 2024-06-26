

.Data types 

</details>

```c#

string stringVar = "Hello World!!";
int intVar = 100;
float floatVar = 10.2f;
char charVar = 'A';
bool boolVar = true;
double d = 11452222.555;

```

.Instance

 </details>

I det her eksempel har jeg lavet en menu hvor brugeren har muligheder for at vælge hvad de vil ind i 

vi er i menu som er i program og brugeren vælger rektangel som går ind i den class der hedder rektangel

```c#

 Rektangel rektangel = new Rektangel();

```

.Gemme noget
</details>

vi skal have den til at retunere navnet daniel der er lavet en metode som retunere daniel 
vi kalder metoden i cunstructoren giver den et nyt navn som er x og får den til at printe det i consoleWriteLine 
```c#
public class hejsa()
{
     object x = Getperson()
     Console.WriteLine(x);
}

public object Getperson()
{
    return "daniel";
}

```

.Access Modifiers

en class/metode/string osv kan have forskellige access modifiers som fx

[public](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/public):

[private](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/private):

[protected](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/protected):

[internal](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/internal):

[protected internal](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/protected-internal):

[private protected](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/private-protected):

 </details>

```c#
internal/private/public class NavnPåCl
{

}

```
.Class 

 </details>

```c#
internal class KlassensNavn
{

}

```

.Constructor

 </details>

```c#

public NavnPåKlassen()
{
            
}

```

.Metode

 </details>

```c#
public void NavnPåMetode()
{

}
```
.Field

 </details>


[https://learn.microsoft.com/en-us/dotnet/csharp/tour-of-csharp/types](https://learn.microsoft.com/en-us/dotnet/csharp/tour-of-csharp/types)

```c#
//[Access modifier] [Type] [ClassName]
public class person
{
      //Field 
      //[Access modifier] [ReturnType] [member/FieldNavn] 
       private string _navn; 

      //[Constructor] 
      //[Access modifier] [TypeNavn/ClassName] [InputParameter]
       public person (string navn = "Mathias")
       {
       
       _navn = navn;

       //[MetodeKald] 
       Person1();
       }
     //[Medtode]
     //[Access modifier] [ReturnType] [MethodName] 
     public void Person1()
     {
        //[FieldKald]
        Console.WriteLine(_navn);
     }
}
```

.Property 

 </details>

```c#
//[Access Modifier] [Type] [ClassName]
public class person
{
   //[Property]
   //[Access Modifier] [DataType] [DataName] [Properties]
   public int Alder {get; set;}

   //[Constructor] 
   //[Access modifier] [TypeNavn/ClassName] [InputParameter]
   public person (int alder = 20)
   {
      Alder = alder;

      //[MetodeKald]
      Person1();
   }
   //[Medtode]
   //[Access modifier] [ReturnType] [MetodeNavn]
   public void Person1()
   {
      Console.WriteLine(Alder);
   }

}
```

.ForeachLoopMedArray

 </details>

```c#

int[] arr = {1,2,3}

//Måder du kan få den til at hvor mange tal der er 
//Console.WriteLine(arr.Lenght); 3
//Console.WriteLine(arr[2]); 3

var collection = arr;

foreach (int item in collection)

{
    Console.WriteLine(item);
}

.ForeachLoopMedArray2

int[] numbers = {1,2,3,4};

foreach (int number in Numbers)

{
    Console.WriteLine(number)
}

```

.ForLoop

 </details>

```c#
  //instatiere  //defiantion //Counter/tæller
for(int i = 0; i < 5 = i++);
{
   Console.WriteLine(i);
}

```

.WhileLoop

 </details>

```c#
//instantiere
int count = 0
       
while (count < 5)
{
    Console.WriteLine(count);
    count++;
}


```

.Emun

 </details>

```c#
public emun operator
{
   plus = 1,
   minus = 2

}

public void hej()
{
  operator.plus
  int value = int.Parse(operator.plus)


}

```

.if 

 </details>

```c#

int age = Convert.ToInt32(Console.ReadLine());

if (age <= 19)
{

Console.WriteLine("Take your kindle");
Console.ReadKey(); 

```
.Visual Code Terminal Github Push

 </details>

```c#
//for at se hvad der er blevet ændret
git status 

//skriv hvad der er blevet ændret 
git commit -m " "

//for at push din hjemmeside 
git push

```
.Visual Code Terminal Github Fejl

 </details>

```c#

Another git process seems to be running in this repository, e.g.
an editor opened by 'git commit'. Please make sure all processes
are terminated then try again. If it still fails, a git process
may have crashed in this repository earlier:
remove the file manually to continue.

skal man ind og slette index.lock som ligger .git mappe 


```

.Filtering Data

 </details>

```c#
5 < 9
er 5 mindre end 9?

No (False) forkert
Yes (True) korrekt


5 > 100
er 50 større end 100

Yes (True) forkert
No (False) korrekt


krodille munden vil spise den største 
15 > 20 så vil munden spise 15 eller 20 den er false da 20 er større og den spiser det største
7 < 13 her spiser krokodillen det største som er 13 og det er true

true og false 

```

.SQL

 </details>

```c#



En FOREIGN KEY er når man refererer til en primary key i et andet table :)

PRIMARY KEY er unique fordi man kan kun have en entry i den og bliver fx brugt til id

CONSTRAINT bliver fx brugt til et relationship imellem en FOREIGN KEY og PRIMARY KEY som sørger for at man ikke kan slette et 
table og miste data på et andet

N for NVARCHAR man bruger det så den kan tage æ, å og ø (unicode)

forskellen på VARCHAR(50) og char(50) er at VARCHAR kan varriere i længdene op til 50 og char vil fylde op til 50 med whitespace

IDENTITY tæller op automatisk når sætter ind på id  

EXEC CreateAccount @UserName = 'Admin', @Password = 'Admin', 

```







