# CPSC 335 Final Project Report

Export this file as a PDF named `Report_ShipSmart_Arias_Khodr-Osman.pdf` and submit it on Canvas.

## 1. Team and project
- Project option: ShipSmart 
- Student A (Parts 1, 2, 3, 7): Kevin Arias
- Student B (Parts 4, 5, 6): Eliyas Khodr-Osman
- Why we chose this project (2-3 sentences): We have chosen to make the ShipSmart project because it sounded the most interesting. Almost everyone shops online, we believe the implementation of this project would show how different algorithms could improve efficiency in shipping operations.

## 2. Links
- Live app (Streamlit Community Cloud): https://shipsmartproject-tfyfcjgiyvvja4aehmw6bu.streamlit.app/
- GitHub repository: https://github.com/K-Arias/ShipSmartProject

## 3. Self-check result
![alt text](image.png)
## 4. Big-O table
| Part | Function | Time complexity | One sentence: why |
|---|---|---|---|
| 1 | build_index |O(n)|Function goes through each record once. |
| 2 | merge_sort |O(n log n)|Function divides list in half mutiples times and merges them back together. |
| 2 | lower_bound |O(log n)|Function iterates for every time search range is halved. |
| 3 | MinHeap.push / pop |O(log n)|Function inserts or removes an element, movng an element up or down of the heap |
| 4 | greedy_select |O(n log n)|Function goes through each item and uses merge sort function to sort by value-weight ratio. |
| 5 | dp_select | | |
| 6 | bfs_reachable | | |
| 6 | dijkstra | | |
| 6 | mst_kruskal | | |
| 7 | kmp_search |O(n+m)|Funtion has a failure table, searches text for patterns. |
| 8 | tour_brute_force | | |
| 8 | tour_heuristic | | |

## 5. Doubling test (Speed report tab)
![alt text](image-1.png)
- For the merge sort function, the ratio averages a 2.12 
- It does match the time complexity O(n log n) because the execution time more then doubles after input size doubles, which is expected

![alt text](image-2.png)
- For the dynamic programming function, the ratio averages 2.02
- It does match the time complexity O(n x C) because the execution time almost exactly doubles after items remain constant and capacity doubles, which is the expected result
## 6. Greedy vs dynamic programming
Using your app, describe one setting where greedy loses to DP. Give the numbers from both, and explain in your own words why greedy's choice was worse.

-greedy looses when the greater weight-value ratio doesnt result in the most efficient output something like that ???

## 7. The NP-hard part
- Up to how many stops does brute force finish in under 5 seconds on your laptop?
- In one example, how far was the heuristic from the exact answer?
- In 2-3 sentences: why can't we use brute force for 50 stops?

## 8. Limitations
Two limitations of your app or of the simulated data.
1. This application uses only simulated data, does not account for real world conditions. 
2. Greedy Algorithm doesn't always output the optimal combination.
## 9. Contributions
Each student writes 2-3 sentences on what they built and tested.

Kevin Arias- I worked on part 1,2,3, and 7, the functions included hash tables, merge sort, binary search, min heaps, and KMP string matching. I tested each function and they all pass through the self-check test provided.
