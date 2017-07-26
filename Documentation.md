Here's some simple documentation on the usage of SMObjects, and what you can do with it. 

First we include SMObjects.
```cpp
#include <SMObjects>
```

Creating an Object is very simple. Note that this object must be freed by using the `delete` keyword
```cpp
Object obj = new Object();
delete obj; // free your handles when you're done!
```

You can create members by using a set method. Here are some examples of this.
```cpp
obj.SetInt("some_int", 32);
obj.SetFloat("some_float", 10.0);
obj.SetString("some_string", "This is a string!");
```

Note: We can't create our own instance variables like we'd be able to in Object Oriented languages, but we can fake them by creating a method map for us. Let's say we're creating a person who has a height, weight, and name.

```cpp
#include <SMObjects>
methodmap Person < Object
{
    Person(char[] name, int height, int weight) // constructor
    {
        Object obj = new Object();
        obj.SetString("name", name);
        obj.SetInt("height", height);
        obj.SetInt("weight", weight);

        return view_as<Person>(obj);
    }

    void GetName(char[] buffer, int maxlen)
    {
        this.GetString("name", buffer, maxlen);
    }

    int GetHeight()
    {
        this.GetInt("height");
    }

    int SetHeight(int height)
    {
        this.SetInt("height", height);
    }

    int GetWeight()
    {
        this.GetInt("weight");
    }

    int SetWeight(int weight)
    {
        this.SetInt("weight", weight);
    }
}
```

So now we can create a Person object

```cpp
Person person = new Person("John", 32, 180);

...

char name[32];
person.GetName(name, sizeof(name));
int weight = person.GetWeight();
int height = person.GetHeight();

PrintToServer("%s : Weight: %i | Height: %i", name, weight, height);

delete person; // clean up
```

There's some example usage. Now go have fun