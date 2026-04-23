# Floor Square Root (Binary Search)

## Intuition
We need the largest number whose square is <= n.
This is a "last valid" binary search problem.

## Approach
- Search space: [1, n]
- If mid*mid <= n → valid → move right
- Else → move left
- Track answer

## Code
#include<iostream>
using namespace std;

int findsqrt(int n){
    if(n<2) return n;

    int low =1;
    int high = n/2;
    int ans =0;
    while(low<=high){
        int mid = low +(high-low)/2;
        if(mid <= n/mid){
            ans = mid;
            low = mid +1;
        }
        else{
            high = mid -1;
        }
    }
    return ans;
}

int main(){
    int n;
    cout<<"enter the number -:";
    cin>>n;

    cout<<"sqrt(floor) of the given number is-:"<<findsqrt(n);
}

## Key Points
- Use mid <= n/mid to avoid overflow
- Return ans (last valid)

## Complexity
Time: O(log n)
Space: O(1)
