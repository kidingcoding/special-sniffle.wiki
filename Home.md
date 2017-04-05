Welcome to the special-sniffle wiki!
/*ROAD TRAFFIC MANAGEMENT SYSTEM*/
#include<iostream>
using namespace std;
class traffic
{
int hv[4];//heavyvehicle
int lv[4];//lightvehicle
int ev[1];//emergencyvehicle
public:
    int x,y;
void getdata(){
cout<<"ENTER THE NUMBER OF VEHICLES ON EACH OF THE FOUR ROADS\n";
for(int i=0;i<4;i++){
cout<<"FOR ROAD "<<i+1<<" ENTER VEHICLES\n";
cout<<"HEAVY VEHICLES LIKE TRUCK,BUSES\n";
cin>>hv[i];
cout<<"LIGHT VEHICLES LIKE TWO WHEELERS\n";
cin>>lv[i];
cout<<"EMERGENCY VEHICLES LIKE AMUBLANCE\n";
cin>>ev[i];
}
}
void change()
{

int temp=ev[0];
for(int i=0;i<4;i++)
{

    if(ev[i]>temp){
        temp=ev[i];
        x=i;
}}
if(temp==0)
{
    int sum[4];
    for(int i=0;i<4;i++)
    {
        sum[i]=hv[i]+lv[i];
    }
    int temp2=sum[0];
    for(int i=0;i<4;i++)
    {
        if(sum[i]>temp2){
            temp2=sum[i];
            x=i;
    }
}

}}
void display()
{
    for(int i=0;i<4;i++)
    {
        if(i==x)
            cout<<"GREEN SIGNAL.TRAFFIC ON THE ROAD"<<i+1<<"IS ALLOWED TO GO."<<endl;
        else cout<<"RED SIGNAL.TRAFFIC ON THE ROAD"<<i+1<<" IS REQUESTED TO WAIT."<<endl;
    }
}


};
int main()
{

    traffic c;
    c.getdata();
    c.change();
    c.display();
}
