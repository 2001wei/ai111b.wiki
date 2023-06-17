看完老師給的參考資料理解，並請ChatGPT產生code

import random
import math

def calculate_distance(city1, city2):
    """計算兩個城市之間的歐氏距離"""
    x1, y1 = city1
    x2, y2 = city2
    return math.sqrt((x2 - x1)**2 + (y2 - y1)**2)

def find_nearest_neighbor(current_city, unvisited_cities):
    """從未訪問的城市中找到最近的鄰居城市"""
    min_distance = float('inf')
    nearest_city = None
    for city in unvisited_cities:
        distance = calculate_distance(current_city, city)
        if distance < min_distance:
            min_distance = distance
            nearest_city = city
    return nearest_city

def tsp_approximation(cities):
    """使用近似最近鄰居算法解決TSP"""
    start_city = random.choice(cities)
    unvisited_cities = set(cities)
    unvisited_cities.remove(start_city)
    current_city = start_city
    tour = [start_city]

    while unvisited_cities:
        nearest_neighbor = find_nearest_neighbor(current_city, unvisited_cities)
        tour.append(nearest_neighbor)
        unvisited_cities.remove(nearest_neighbor)
        current_city = nearest_neighbor

    return tour

# 測試程式碼
# 假設我們有一些城市的座標
cities = [(0, 0), (1, 5), (2, 3), (5, 2), (6, 4)]

# 使用近似最近鄰居算法找到TSP的解
best_tour = tsp_approximation(cities)

print("最佳旅行路線:")
for city in best_tour:
    print(city)


測資結果
![](https://img.onl/Ej4Vvo)