# RoboDojo Evaluation Summary

## Overview (by capability dimension)

Progress † marks incomplete evaluation (126 = 42 tasks × 3 seeds). Cells show `mean ±std` across seeds; scores reflect completed cells only. Policies are sorted by overall Avg SR.

| Policy | Progress | Generalization SR (%) | Generalization Score | Precision SR (%) | Precision Score | Long-Horizon SR (%) | Long-Horizon Score | Memory SR (%) | Memory Score | Open SR (%) | Open Score | Avg SR (%) | Avg Score |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| XX_WAM_MEM | 100% | 32.67 ±0.36 | 37.75 ±0.47 | 35.83 ±1.03 | 43.84 ±1.60 | 29.08 ±1.64 | 47.38 ±2.01 | 56.89 ±1.03 | 57.17 ±1.06 | 14.83 ±0.51 | 15.45 ±0.63 | 33.86 ±0.29 | 40.31 ±0.37 |

## Generalization: Standard vs Random (25 episodes each)

Each cell shows `mean ±std` across seeds, averaged over the 12 Generalization tasks with completed data for that half. Δ = Random − Standard (mean SR). Sorted by Standard SR.

| Policy | Standard SR (%) | Standard Score | Random SR (%) | Random Score | Δ SR | Δ Score |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| XX_WAM_MEM | 45.67 ±1.09 | 52.34 ±0.88 | 19.67 ±1.78 | 23.16 ±1.73 | -26.00 | -29.18 |

### Per-task Standard vs Random

Additional view only: each of the 12 Generalization tasks is listed as the 25-episode standard split and its `_random` sibling. Columns match the per-policy all-task tables. Existing merged 50-episode scores are unchanged.

#### XX_WAM_MEM

| Task | Seed 0 SR (%) | Seed 0 Score | Seed 1 SR (%) | Seed 1 Score | Seed 2 SR (%) | Seed 2 Score | Avg SR (%) | Avg Score |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| <nobr>stack_bowls</nobr> | 88 | 89.80 | 96 | 96.60 | 96 | 96.60 | 93 ±4 | 94.33 ±3.40 |
| <nobr>stack_bowls_random</nobr> | 52 | 58.00 | 68 | 71.00 | 60 | 65.40 | 60 ±8 | 64.80 ±6.50 |
| <nobr>push_T</nobr> | 4 | 4.00 | 4 | 4.00 | 12 | 12.00 | 7 ±4 | 6.67 ±4.00 |
| <nobr>push_T_random</nobr> | 4 | 4.00 | 8 | 8.00 | 4 | 4.00 | 5 ±2 | 5.33 ±2.00 |
| <nobr>pack_objects_into_box</nobr> | 4 | 33.60 | 0 | 31.60 | 12 | 40.40 | 5 ±6 | 35.20 ±4.40 |
| <nobr>pack_objects_into_box_random</nobr> | 0 | 13.80 | 8 | 25.40 | 0 | 19.20 | 3 ±4 | 19.47 ±5.80 |
| <nobr>fold_clothes</nobr> | 72 | 74.40 | 72 | 74.40 | 80 | 82.40 | 75 ±4 | 77.07 ±4.00 |
| <nobr>fold_clothes_random</nobr> | 72 | 77.60 | 72 | 77.60 | 72 | 76.80 | 72 ±0 | 77.33 ±0.40 |
| <nobr>hang_mugs</nobr> | 44 | 60.40 | 44 | 61.40 | 44 | 61.80 | 44 ±0 | 61.20 ±0.70 |
| <nobr>hang_mugs_random</nobr> | 0 | 1.20 | 0 | 0.60 | 0 | 3.00 | 0 ±0 | 1.60 ±1.20 |
| <nobr>sweep_blocks</nobr> | 28 | 28.00 | 8 | 8.00 | 28 | 28.00 | 21 ±10 | 21.33 ±10.00 |
| <nobr>sweep_blocks_random</nobr> | 4 | 4.00 | 0 | 0.00 | 4 | 4.00 | 3 ±2 | 2.67 ±2.00 |
| <nobr>pour_liquid_into_cup</nobr> | 60 | 60.00 | 72 | 72.00 | 48 | 48.00 | 60 ±12 | 60.00 ±12.00 |
| <nobr>pour_liquid_into_cup_random</nobr> | 8 | 8.00 | 8 | 8.00 | 12 | 12.00 | 9 ±2 | 9.33 ±2.00 |
| <nobr>make_toast</nobr> | 64 | 72.00 | 60 | 68.00 | 68 | 79.00 | 64 ±4 | 73.00 ±5.50 |
| <nobr>make_toast_random</nobr> | 0 | 5.00 | 4 | 8.00 | 0 | 3.00 | 1 ±2 | 5.33 ±2.50 |
| <nobr>arrange_largest_number</nobr> | 16 | 21.60 | 4 | 14.40 | 4 | 10.40 | 8 ±6 | 15.47 ±5.60 |
| <nobr>arrange_largest_number_random</nobr> | 0 | 3.80 | 0 | 5.20 | 4 | 9.20 | 1 ±2 | 6.07 ±2.70 |
| <nobr>sort_nesting_dolls_by_size</nobr> | 24 | 24.00 | 36 | 36.00 | 24 | 24.00 | 28 ±6 | 28.00 ±6.00 |
| <nobr>sort_nesting_dolls_by_size_random</nobr> | 0 | 0.00 | 0 | 0.00 | 0 | 0.00 | 0 ±0 | 0.00 ±0.00 |
| <nobr>store_laptop_and_headphones</nobr> | 72 | 82.40 | 56 | 65.60 | 48 | 60.80 | 59 ±12 | 69.60 ±10.80 |
| <nobr>store_laptop_and_headphones_random</nobr> | 0 | 2.40 | 0 | 3.20 | 0 | 1.60 | 0 ±0 | 2.40 ±0.80 |
| <nobr>stack_blocks</nobr> | 88 | 89.80 | 80 | 82.40 | 84 | 86.40 | 84 ±4 | 86.20 ±3.70 |
| <nobr>stack_blocks_random</nobr> | 68 | 72.20 | 92 | 92.60 | 84 | 85.80 | 81 ±12 | 83.53 ±10.20 |
| **Avg Standard** | 47.0 | 53.33 | 44.3 | 51.20 | 45.7 | 52.48 | 46 ±1 | 52.34 ±1.07 |
| **Avg Random** | 17.3 | 20.83 | 21.7 | 24.97 | 20.0 | 23.67 | 20 ±2 | 23.16 ±2.07 |

## XX_WAM_MEM

| Task | Seed 0 SR (%) | Seed 0 Score | Seed 1 SR (%) | Seed 1 Score | Seed 2 SR (%) | Seed 2 Score | Avg SR (%) | Avg Score |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| <nobr>align_blocks</nobr> | 60 | 60.00 | 76 | 76.00 | 66 | 66.00 | 67 ±8 | 67.33 ±8.00 |
| <nobr>arrange_largest_number</nobr> | 8 | 12.70 | 2 | 9.80 | 4 | 9.80 | 5 ±3 | 10.77 ±1.45 |
| <nobr>build_tower</nobr> | 72 | 79.60 | 78 | 83.40 | 74 | 79.60 | 75 ±3 | 80.87 ±1.90 |
| <nobr>classify_objects</nobr> | 46 | 55.80 | 40 | 53.00 | 40 | 49.60 | 42 ±3 | 52.80 ±3.10 |
| <nobr>classify_objects_by_language</nobr> | 2 | 4.60 | 0 | 3.00 | 0 | 3.80 | 1 ±1 | 3.80 ±0.80 |
| <nobr>cover_blocks</nobr> | 100 | 100.00 | 100 | 100.00 | 100 | 100.00 | 100 ±0 | 100.00 ±0.00 |
| <nobr>deposit_coin</nobr> | 26 | 30.80 | 18 | 24.80 | 14 | 19.20 | 19 ±6 | 24.93 ±5.80 |
| <nobr>fasten_screws</nobr> | 52 | 72.20 | 44 | 69.60 | 60 | 79.40 | 52 ±8 | 73.73 ±4.90 |
| <nobr>fill_egg_holder</nobr> | 0 | 8.20 | 0 | 8.80 | 2 | 13.80 | 1 ±1 | 10.27 ±2.80 |
| <nobr>fill_pen_holder</nobr> | 22 | 40.60 | 10 | 32.50 | 28 | 50.50 | 20 ±9 | 41.20 ±9.00 |
| <nobr>fold_clothes</nobr> | 72 | 76.00 | 72 | 76.00 | 76 | 79.60 | 73 ±2 | 77.20 ±1.80 |
| <nobr>general_pickup</nobr> | 32 | 32.00 | 18 | 18.00 | 28 | 28.00 | 26 ±7 | 26.00 ±7.00 |
| <nobr>hang_mugs</nobr> | 22 | 30.80 | 22 | 31.00 | 22 | 32.40 | 22 ±0 | 31.40 ±0.80 |
| <nobr>imitate_sorting_sequence</nobr> | 0 | 1.80 | 0 | 1.30 | 2 | 3.90 | 1 ±1 | 2.33 ±1.30 |
| <nobr>insert_key</nobr> | 0 | 13.50 | 0 | 13.80 | 0 | 12.60 | 0 ±0 | 13.30 ±0.60 |
| <nobr>insert_tubes</nobr> | 34 | 52.00 | 46 | 64.00 | 44 | 59.60 | 41 ±6 | 58.53 ±6.00 |
| <nobr>make_kong</nobr> | 56 | 56.00 | 40 | 40.00 | 44 | 44.00 | 47 ±8 | 46.67 ±8.00 |
| <nobr>make_toast</nobr> | 32 | 38.50 | 32 | 38.00 | 34 | 41.00 | 33 ±1 | 39.17 ±1.50 |
| <nobr>match_and_pick_from_conveyor</nobr> | 88 | 88.00 | 90 | 90.00 | 88 | 88.00 | 89 ±1 | 88.67 ±1.00 |
| <nobr>organize_table</nobr> | 16 | 68.00 | 20 | 67.50 | 10 | 66.50 | 15 ±5 | 67.33 ±0.75 |
| <nobr>pack_objects_into_box</nobr> | 2 | 23.70 | 4 | 28.50 | 6 | 29.80 | 4 ±2 | 27.33 ±3.05 |
| <nobr>pick_from_conveyor_by_image</nobr> | 0 | 0.00 | 0 | 0.00 | 0 | 0.00 | 0 ±0 | 0.00 ±0.00 |
| <nobr>play_Xylophone</nobr> | 46 | 46.00 | 38 | 38.00 | 32 | 32.00 | 39 ±7 | 38.67 ±7.00 |
| <nobr>play_stacking_toy</nobr> | 12 | 31.60 | 8 | 24.20 | 14 | 36.60 | 11 ±3 | 30.80 ±6.20 |
| <nobr>play_tic_tac_toe</nobr> | 0 | 30.70 | 2 | 32.80 | 2 | 35.30 | 1 ±1 | 32.93 ±2.30 |
| <nobr>plug_in_charger</nobr> | 4 | 4.00 | 10 | 10.00 | 0 | 0.00 | 5 ±5 | 4.67 ±5.00 |
| <nobr>pour_balls_into_vase</nobr> | 54 | 54.00 | 62 | 62.00 | 52 | 52.00 | 56 ±5 | 56.00 ±5.00 |
| <nobr>pour_by_language</nobr> | 0 | 0.00 | 0 | 0.00 | 0 | 0.00 | 0 ±0 | 0.00 ±0.00 |
| <nobr>pour_liquid_into_cup</nobr> | 34 | 34.00 | 40 | 40.00 | 30 | 30.00 | 35 ±5 | 34.67 ±5.00 |
| <nobr>press_by_number</nobr> | 100 | 100.00 | 98 | 98.00 | 100 | 100.00 | 99 ±1 | 99.33 ±1.00 |
| <nobr>push_T</nobr> | 4 | 4.00 | 6 | 6.00 | 8 | 8.00 | 6 ±2 | 6.00 ±2.00 |
| <nobr>put_bottles_into_dustbin</nobr> | 96 | 97.30 | 96 | 97.60 | 94 | 96.10 | 95 ±1 | 97.00 ±0.75 |
| <nobr>solve_equation</nobr> | 14 | 14.00 | 6 | 6.00 | 10 | 10.00 | 10 ±4 | 10.00 ±4.00 |
| <nobr>sort_nesting_dolls_by_size</nobr> | 12 | 12.00 | 18 | 18.00 | 12 | 12.00 | 14 ±3 | 14.00 ±3.00 |
| <nobr>stack_blocks</nobr> | 78 | 81.00 | 86 | 87.50 | 84 | 86.10 | 83 ±4 | 84.87 ±3.25 |
| <nobr>stack_blocks_by_language</nobr> | 10 | 11.60 | 14 | 15.20 | 20 | 22.00 | 15 ±5 | 16.27 ±5.20 |
| <nobr>stack_bowls</nobr> | 70 | 73.90 | 82 | 83.80 | 78 | 81.00 | 77 ±6 | 79.57 ±4.95 |
| <nobr>store_laptop_and_headphones</nobr> | 36 | 42.40 | 28 | 34.40 | 24 | 31.20 | 29 ±6 | 36.00 ±5.60 |
| <nobr>store_tools_in_toolbox</nobr> | 0 | 0.00 | 0 | 0.00 | 0 | 0.50 | 0 ±0 | 0.17 ±0.25 |
| <nobr>swap_T</nobr> | 32 | 32.00 | 34 | 34.00 | 44 | 44.00 | 37 ±6 | 36.67 ±6.00 |
| <nobr>swap_blocks</nobr> | 18 | 18.00 | 14 | 14.00 | 16 | 16.00 | 16 ±2 | 16.00 ±2.00 |
| <nobr>sweep_blocks</nobr> | 16 | 16.00 | 4 | 4.00 | 16 | 16.00 | 12 ±6 | 12.00 ±6.00 |
| **Avg (per seed)** | 32.8 | 39.22 | 32.3 | 38.92 | 32.8 | 39.66 | 33 ±0 | 39.27 ±0.37 |

