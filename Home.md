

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
internal class KlassenNavn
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
.Eksempel

 </details>

```c#
public class person
{
      //[Access modifier] [ReturnType] [TypeNavn] 
       private string _navn; 

      //[Constructor] 
      //[Access modifier] [valueType] [TypeNavn]
       public person (string navn = "Mathias")
       {
       
       _navn = navn; 
       Person1();
       }
     //[Access modifier] [ReturnType] [TypeNavn] 
     public void Person1()
     {
        Console.WriteLine(_navn);
     }
}
```

.Eksempel2

 </details>

```c#

public class person
{
   public int alder {get; set;}

   public person (int alder = 20)
   {
      Alder = alder;
      Person1();
   }

   public void Person1()
   {
      Console.WriteLine(alder);
   }

}
```


