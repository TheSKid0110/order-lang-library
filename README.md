# Libraries for Order

Small files that make everyday things easier. Everything here is for Windows x64 and [Order](https://github.com/TheSKid0110/order-lang). They need Order 0.10.12 or newer.

Put the `.ord` files next to your program and include what you need. `print.ord` and `string.ord` use `number.ord`, `list.ord` uses `string.ord`, `file.ord` uses `list.ord`, and `input.ord` uses `print.ord` and `list.ord`, so keep the files together. Then build as usual:

~~~bat
orderc main.ord -o main.exe
main.exe
~~~

| File | What it is for |
| --- | --- |
| [print.ord](#printord) | Show text, numbers and lists in the console |
| [string.ord](#stringord) | Text that can grow |
| [list.ord](#listord) | A list of any type that grows |
| [file.ord](#fileord) | Read and write files |
| [input.ord](#inputord) | Ask for text and numbers in the console |
| [number.ord](#numberord) | Turn numbers into text and back |

Small programs to start from are in [examples](examples).

## print.ord

~~~cpp
#include "print.ord"

int main() {
    int scores[3]{8, 10, 6};
    print("Hello");
    print("Scores: ", scores);
    write("This stays ");
    print("on one line");
    return 0;
}
~~~

~~~text
Hello
Scores: [8, 10, 6]
This stays on one line
~~~

`print` shows its values one after another and starts a new line. `write` does the same without the new line. Neither adds spaces between values.

| Value | Shown as |
| --- | --- |
| Text, `char` | The text, up to its end |
| Whole numbers | `42`, `-7`. An `unsigned char` is a number too |
| `float`, `double` | `0.1`, `1.0`, `1e+20` |
| `bool` | `true` or `false` |
| Arrays | `[1, 2, 3]`, and grids as `[[1, 2], [3, 4]]` |
| Pointers | `0xabc` or `null`. A `char` pointer shows its text |
| Your own struct | Whatever its `text()` method returns |

Accents and other UTF-8 text work in the console. Enums, structs without `text()` and arrays with three or more dimensions are not supported.

## string.ord

Text that can grow. It cleans up after itself, and copies are separate.

~~~cpp
#include "print.ord"
#include "string.ord"

int main() {
    string name{"Ada"};
    name += " Lovelace";
    print(name, " has ", name.length(), " letters");
    if (name.contains("Love")) print("Found at ", name.find("Love"));

    string score = string{"Score: "} + 42;
    print(score);
    return 0;
}
~~~

~~~text
Ada Lovelace has 12 letters
Found at 4
Score: 42
~~~

| You write | What it does |
| --- | --- |
| `string s{"text"};` | Makes a string. `string s = "text";` does not work in Order |
| `s = "new";` `s += "more";` | Replaces the text, or adds to the end. Numbers and letters can be added too |
| `s + "more"` | Makes a new string |
| `==` `!=` `<` `>` `<=` `>=` | Compares by bytes, so capitals come before small letters |
| `s[0]` | One `char`, to read or change. The position is not checked |
| `for (char c : s)` | Goes through every `char`. `char& c` can change them |
| `s.length()` `s.is_empty()` `s.clear()` | `countof(s)` is the length too |
| `s.find("a")` `s.find("a", 5)` | Position of the first match, or -1. The second starts at 5 |
| `s.contains("a")` `s.starts_with("a")` `s.ends_with("a")` | `true` or `false` |
| `s.part(2, 3)` | A copy of 3 bytes from position 2 |
| `s.replace("a", "b")` | Changes every match |
| `s.text()` | A `const char*` for Windows functions. Use it before the string changes |

Lengths and positions count bytes, so a letter such as `é` counts as two.

## list.ord

A list of any type that grows. It cleans up after itself, and copies are separate.

~~~cpp
#include "print.ord"
#include "list.ord"

int main() {
    list<int> numbers;
    numbers.add(3, 1, 2);
    numbers.sort();
    print(numbers, " has ", numbers.length(), " items");

    list<string> names;
    names.add("Ada", "Bob");
    for (string& name : names) print(name);
    return 0;
}
~~~

~~~text
[1, 2, 3] has 3 items
Ada
Bob
~~~

| You write | What it does |
| --- | --- |
| `list<int> a;` `list<int> a{array};` | An empty list, or one filled from an array. `list<int> a{1, 2, 3}` does not work in Order |
| `a.add(5)` `a.add(1, 2, 3)` | Adds items at the end |
| `a.insert(0, 5)` | Puts an item at a position and moves the later ones up |
| `a.remove_at(0)` `a.remove_last()` `a.clear()` | Removes one item, the last one, or all |
| `a[0]` | One item, to read or change. The position is not checked |
| `for (int x : a)` | Goes through every item. `int& x` can change them |
| `a.length()` `a.is_empty()` | `countof(a)` is the length too |
| `a.find(5)` `a.contains(5)` | Position of the first equal item or -1, and `true` or `false` |
| `a.sort()` `a.reverse()` | Smallest first. Equal items keep their order |
| `a.text()` | The items as a `string`, such as `[1, 2, 3]`. `print` uses it |

Your own structs work too. They need `operator<` for `sort`, `operator==` for `find` and `contains`, and `text()` for `print`. A list can hold other lists, but not arrays.

A reference to an item, such as `auto& first = a[0];`, is only safe until the list changes.

## file.ord

Reads and writes whole files.

~~~cpp
#include "print.ord"
#include "file.ord"

int main() {
    write_file("notes.txt", "milk\nbread\n");
    append_file("notes.txt", "apples\n");

    list<string> lines;
    if (!read_lines("notes.txt", lines)) {
        print("Could not read notes.txt");
        return 1;
    }
    print(lines.length(), " lines, the first is ", lines[0]);
    delete_file("notes.txt");
    return 0;
}
~~~

~~~text
3 lines, the first is milk
~~~

Every function returns `true` when it worked and `false` when it did not.

| You write | What it does |
| --- | --- |
| `read_file("a.txt", text)` | Puts the whole file in a `string`. It is empty if that fails |
| `write_file("a.txt", text)` | Makes the file, or replaces everything in it |
| `append_file("a.txt", text)` | Adds to the end, and makes the file if needed |
| `read_lines("a.txt", lines)` | Puts each line in a `list<string>`, without line endings |
| `write_lines("a.txt", lines)` | Writes each item of a list on its own line |
| `file_exists("a.txt")` | `false` for folders too |
| `delete_file("a.txt")` | Deletes the file for good, not to the recycle bin |

Paths are UTF-8 and start from the folder the program runs in. In Order text a backslash is written `\\`, and `/` works too. `read_file` and `write_file` keep every byte as it is. `write_lines` ends lines with `\n`, and `read_lines` accepts `\n` and Windows `\r\n`.

Read first and print on the next line. In `print(read_file("a.txt", text), text)` Order works out the last value first, so it shows the old text.

## input.ord

Asks for text and numbers in the console.

~~~cpp
#include "input.ord"

int main() {
    string name;
    int age{0};
    ask("What is your name? ", name);
    ask("How old are you? ", age);
    print("Hello ", name, ", next year you will be ", age + 1);
    return 0;
}
~~~

~~~text
What is your name? Ada
How old are you? old
Please type a whole number, up to about 2 billion.
How old are you? 36
Hello Ada, next year you will be 37
~~~

The variable decides what is a good answer. For anything else, `ask` explains what it needs and asks again.

| Variable | Good answers |
| --- | --- |
| `string` | Any line, also an empty one |
| Whole numbers | `42`, `-7`, if the number fits in the variable |
| `float`, `double` | `2.5`, `-1`, `1e3`. The decimal sign is a point |
| `bool` | `yes`, `no`, `y` or `n`, in small or capital letters |
| `char` | One letter. Letters such as `é` do not fit in a `char` |

`read_line(text)` reads one line without asking anything. Both return `false` when there is no more input, for example after Ctrl+Z or at the end of a file sent to the program.

## number.ord

`number_to_text(&text, value)` writes a number into a `char text[40]` and returns its length.

`text_to_number(text, value)` goes the other way. The text is a `const char*`, such as `line.text()`. It returns `false` and leaves the value alone if the text is not a number or does not fit.

## License

[MIT](LICENSE).
