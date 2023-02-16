## Purpose
To document the most minimal implementations for developing a functional interface using a brute forced approach. Many of the implementations here will be of before having been refactored to leverage OOP, polymorphism, inheritance, and composition.

### Linear Potentiometers
Mbed OS 6:
```C++
int main() {
  LinearPotentiometer p(PF_4);
  AnalogIn a(PF_4);

  while (true) {
    unsigned short d = a.read_u16();
    double e = p.read();
    // printf ("[%d,%d]\n",d, e);
    cout << d << "\t" << e << endl;
    // printf("%f \n", d);
  }
}
````