---
title: "볼록껍질 (convex hull)"
date: 2026-11-016
categories: [ps 개념]
---

# 볼록껍질 (convex hull) 알고리즘 기본 템블릿입니다

// 추가예정



``` cpp
#include <bits/stdc++.h>
using namespace std;


struct Point{
    int x, y;

    const bool operator<(const Point& ref) const{
        if(x == x.ref) return y < ref.y;
        return x < ref.x;
    }
};

int main(){

    int n;
    
    return 0;
}


```