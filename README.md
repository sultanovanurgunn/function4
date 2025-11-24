# function4
#include <iostream>
using namespace std;

void saheveperimetr(double a){
    double S=a*a;
    double  P=a*4;
    cout<<"SAHE="<<S<<endl;
    cout<<"PERIMETR="<<P<<endl;
}
  int main(){
      double a;
      cout<<"kvadratin terefini daxil edin";
      cin>>a;
      saheveperimetr(a);
  
    return 0;
}
