---
title: "볼록껍질 (convex hull)"
date: 2026-11-16
categories: [ps 개념]
---

# 볼록껍질 (convex hull) 알고리즘 기본 템블릿입니다


``` cpp
#include <bits/stdc++.h>
using namespace std;

#define ll long long

struct Point{
    ll x, y;

    bool operator<(const Point& ref) const{
        if(x == ref.x) return y < ref.y;
        return x < ref.x;
    }
};

ll func(Point a, Point b, Point c)
{
    // feat. 신발끈 공식
    // 음수 양수, 즉 부호에 따라 방향을 알 수 있음
    // 넓이가 필요하다면 값에 2를 나누고 절댓값을 씌우기
    return (a.x*b.y + b.x*c.y + c.x*a.y - a.y*b.x - b.y*c.x - c.y*a.x);
}

int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    int n;

    cin >> n;

    vector<Point> a(n);

    for(int i = 0 ; i < n ; i++){
        cin >> a[i].x >> a[i].y;
    }

    sort(a.begin(), a.end());

    vector<Point> hull, t;

    for(int i = 0 ; i < n ; i++){
        while(hull.size() > 1 && func(hull[hull.size()-2], hull[hull.size()-1], a[i]) > 0){
            hull.pop_back();
        }
        while(t.size() > 1 && func(t[t.size()-2], t[t.size()-1], a[i]) < 0){
            t.pop_back();
        }

        hull.push_back(a[i]);
        t.push_back(a[i]);
    }

    t.pop_back();
    while(!t.empty()){
        hull.push_back(t[t.size()-1]);
        t.pop_back();        
    }
    hull.pop_back();

    for(int i = 0 ; i < hull.size() ; i++) cout << hull[i].x << " " << hull[i].y << endl;
    
    return 0;
}


```

