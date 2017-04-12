```csharp
using System;
using System.Collections.Generic;
using System.Linq;

// Welcome to Coursera's Phone Screen

// Given a paragraph of text, format it according to the following rules:
// - each line should have exactly L characters
// - each line is fully (left and right) justified, unless there is only one word on the line, in which case it should be left justified
// - extra spaces between words should be distributed as evenly as possible
// - the number of spaces between words should monotonically decrease from left to right
// - the last line should be left justified with no extra spaces between words

// Input: Coursera provides universal access to the world’s best education, partnering with top universities and organizations to offer courses online.

// Output (L=30):

// Coursera   provides  universal
// access  to  the  world’s  best
// education, partnering with top
// universities and organizations
// to offer courses online.

namespace ConsoleApps {
    internal class Coursera {
        int _L = 30;

        public void Start() {
            Format("Coursera provides universal access to the world’s best education, partnering with top universities and organizations to offer courses online.");
            Console.WriteLine();

            Format("I have also been through interviews where every single one of the interviewers asked a BST question. Speculating on reasons for this is neither here nor there.");
            Console.WriteLine();

            Format("Most recently, Gayle spent three years at Google as a Software Engineer and was one of the company's lead interviewers. She interviewed over 120 candidates in the U.S. and abroad, and led much of the recruiting for her alma mater, the University of Pennsylvania.");
            Console.WriteLine();
        }

        public void Format(string input) {
            Console.WriteLine(input);
            Console.WriteLine();

            var words = input.Split(' ');
            var lines = new List<string>();
            var line = String.Empty;
            foreach (var word in words) {
                if (line.Length + word.Length + 1 <= _L) {
                    line = line + " " + word;
                }
                else {
                    line = line.Trim();
                    lines.Add(line);
                    line = word;
                }
            }
            lines.Add(line);

            var newLines = JustifyLines(lines);

            foreach (var l in newLines) {
                Console.WriteLine(l);
            }
        }

        private List<string> JustifyLines(List<string> lines) {
            var newLines = new List<string>();

            for (int i = 0; i < lines.Count; i++) {
                var line = lines[i];

                if (line.Length < _L && i < lines.Count-1) { 
                    while (line.Length < _L) {
                        line = AddSpacesEvenly(line);
                    }
                    newLines.Add(line);
                }
                else { // when the current line's size is L then there's nothing to justify. also we don't justify the last line.
                    newLines.Add(line);
                }
            }
            return newLines;
        }

        private string AddSpacesEvenly(string line) { // line: [C,o,u,r,s,e,r,a, ,p,r,o,v,i,d,e,s, ,u,n,i,v,e,r,s,a,l]
            var newLine = line.ToCharArray().ToList();
            for (int i = 0; i < newLine.Count; i++) {
                if (i + 1 < newLine.Count && newLine.Count < _L) {
                    var a = newLine[i];
                    var b = newLine[i + 1];
                    if (a == ' ' && a != b) { // the current character is the last empty/space character between words.
                        newLine.Insert(i, a);
                        i += 2; // need to move the index as we added one more element to the array.
                    }
                } else {
                    break;
                }
            }
            return new string(newLine.ToArray()); // newLine: [C,o,u,r,s,e,r,a, , ,p,r,o,v,i,d,e,s, , ,u,n,i,v,e,r,s,a,l]
        }
    }
}
```