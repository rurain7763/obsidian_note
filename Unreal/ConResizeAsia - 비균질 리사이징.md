---
tags:
  - 논문
  - 컴퓨터그래픽스
  - mesh-deformation
---

# 복잡한 3D 모델의 비균질 리사이징

**원문** · *Non-homogeneous Resizing of Complex Models*  
**저자** · Vladislav Kraevoy, Alla Sheffer, Ariel Shamir, Daniel Cohen-Or  
**읽는 순서** · 시계 비교 → 연료 탱크의 취약도 → 두 번의 최적화 → 등롱의 한계

[원문 PDF](<file:///C:/Users/JUNGLE/Desktop/Document/ConResizeAsia_final.pdf>) · [2D 비교 실습](ConResizeAsia-demo.html)

> [!summary] 한 문장 요약
> 목표 치수는 모델 전체에서 맞춘다. 모양이 쉽게 망가지는 부위에는 축별 배율 차이를 줄인다. 나머지 부위에 더 많은 변형을 배분한다.

## 1. 어떤 문제를 푸는가

![[Unreal/ConResizeAsia-assets/figure-01.png]]

*시계. 왼쪽부터 원본, 전역 비균일 스케일, 논문의 방법, 변형 전 격자, 변형 후 격자. 두 번째 시계의 눈금판이 가로로 늘어난다. 세 번째 시계에서는 원형에 가까운 모양을 유지한다.*

시계의 폭을 늘린다고 가정한다. 가로 배율을 모든 점에 똑같이 적용하면 원형 눈금판이 타원이 된다. 눈금판 주변의 폭을 더 늘리면 눈금판의 원형에 가까운 모양을 유지할 수 있다. 눈금판 자체의 크기도 달라질 수 있다. 세 축의 배율이 같으면 크기가 달라져도 비율은 유지된다.

| 용어 | 배율을 적용하는 방법 |
| --- | --- |
| 균일 스케일 (uniform scaling) | 세 축에 같은 배율을 적용한다. |
| 전역 비균일 스케일 (global non-uniform scaling) | 축별 배율은 다를 수 있다. 같은 축의 배율은 모든 위치에서 같다. |
| 비균질 리사이징 (non-homogeneous resizing) | 축별 배율을 위치마다 다르게 배분한다. |

### 같은 폭을 만드는 두 방법

![[Unreal/ConResizeAsia-assets/scaling-comparison.png]]

위에서부터 원본, 전역 비균일 스케일, 비균질 리사이징 예시다. 세 그림에서 높이는 같다. 두 결과에서 **노란 칸의 폭**과 **원 모양**을 비교한다.

## 2. 어느 부위를 보호하는가

**취약도(vulnerability)**는 특정 축으로 비균일하게 늘릴 때 표면이 얼마나 쉽게 변형되는지를 나타낸다. 같은 표면도 늘리는 방향에 따라 취약도가 달라진다. (§4, pp. 3–4)

### 스케일 축에 대한 법선 투영

![[Unreal/ConResizeAsia-assets/normal-and-scale-direction.png]]

*스케일 축과 표면 법선의 관계. 왼쪽은 스케일 축이 표면에 접하는 경우이며, 오른쪽은 스케일 축이 법선과 평행한 경우이다.*

단위 법선과 단위 스케일 축의 내적에 절댓값을 취하면 법선 투영값을 얻는다. 두 방향이 직교하면 투영값은 0이며, 평행하면 1이다. 논문은 이 값과 방향별 법곡률을 함께 사용하여 표면의 취약도를 계산한다.

### 법선 투영값에서 표면 취약도까지

1. **삼각형마다 초기 점수를 구한다.** 법선과 스케일 축을 내적한 뒤 절댓값을 취한다. 예를 들어 빨대의 길이 방향은 옆면의 법선과 직교하므로 초기 점수는 0이다.
2. **이웃 삼각형의 점수를 반영한다.** 이미 구한 투영값을 변을 공유하는 이웃의 값과 가중 평균한다. 가중치는 법선의 유사도와 공유 변의 길이에 근거한다. 원문은 두 요소를 결합하는 식이나 정규화 방법을 제시하지 않는다. 이 과정은 같은 곡면에서 삼각형 경계를 지날 때 점수가 갑자기 달라지는 현상을 줄인다. 아래 수식의 $s_u$는 이 과정을 거친 값이다.
3. **늘리는 방향으로 표면이 얼마나 휘는지 확인한다.** 세로로 세운 원통의 옆면에 손가락을 댄다. 위로 움직이면 직선을 따라간다. 옆으로 움직이면 원통의 둘레를 따라 휜다. 이처럼 같은 점에서도 어느 방향으로 표면을 따라가는지에 따라 곡률이 달라진다.

   곡률을 계산하려면 먼저 표면 위에서 따라갈 방향을 정한다. 이를 위해 스케일 축에서 **표면에 수직인 성분을 빼고, 표면에 평행한 성분만 사용한다.** 이 연산을 접평면 투영이라고 한다. 그 방향의 곡률을 삼각형의 세 꼭짓점에서 계산하고 평균한 값이 $kappa_u$이다. 계산 전에 날카로운 모서리를 기준으로 표면을 나눈다.

   법선 투영값이 비슷한 두 표면을 비교하면 곡률의 역할이 드러난다. 원뿔을 축 방향으로 늘리면 옆면의 기울기는 바뀌지만 원뿔 형태는 유지된다. 구를 같은 방향으로 늘리면 전체가 타원체처럼 변한다. 논문은 방향별 곡률을 사용하여 이 차이를 취약도에 반영한다.

투영값이 낮으면 취약도도 낮다. 투영값이 같다면 방향별 곡률이 큰 면의 취약도가 더 높다.

$$
\theta_u = s_u(\epsilon_\kappa + \kappa_u)
$$

여기서 $u$는 스케일 축이다. $s_u$는 법선 투영 기반 항이다. $\kappa_u$는 방향별 법곡률이다. 저자는 두 값을 각각 제한한 뒤 0에서 1 사이로 정규화한다. 제한값은 각각 $0.1$과 $1/(3d)$다. $d$는 경계 상자의 대각선 길이다. $\epsilon_\kappa=10^{-4}$다.

**원통 예제.** 원통의 옆면에서 법선은 원통의 중심축과 수직이다. 중심축으로 늘리면 옆면은 쉽게 늘어나고 단면의 원형은 유지된다. 옆으로 늘리면 단면은 타원이 될 수 있다. 아래 연료 탱크에서 같은 표면의 색이 스케일 축마다 어떻게 바뀌는지 확인한다.

![[Unreal/ConResizeAsia-assets/figure-06.png]]

*연료 탱크의 방향별 취약도. 아래 세 그림은 서로 다른 스케일 축을 사용한다. 빨간색은 취약도가 높은 표면을 뜻한다.*

## 3. 왜 메시를 보호 격자에 넣는가

2번에서 구한 취약도는 **어느 표면의 모양을 더 강하게 보호해야 하는지** 알려 준다. 다음 목표는 전체 폭을 바꾸면서, 서로 가까운 부품이 공간 안에서 함께 움직이게 하는 것이다.

시곗바늘과 눈금판은 서로 가까워도 정점을 공유하지 않을 수 있다. 메시의 정점 연결만 따라가면 두 부품 사이의 빈 공간을 가로질러 변형을 조절하기 어렵다. 그래서 **모델 전체를 감싸는 격자 하나를 두고, 표면과 부품 사이의 공간에 같은 변형을 적용한다.** 같은 셀에 들어 있는 정점들은 부품이 달라도 같은 셀의 변형을 따른다. 이웃 셀은 격자 꼭짓점을 공유하므로 그 경계에서 변형이 이어진다.

격자에 보호 정보를 전달하려면 각 셀과 교차하는 삼각형을 찾는다. 셀은 축마다 삼각형들의 취약도 중 가장 큰 값을 저장한다. 한 셀에 취약한 삼각형이 하나만 들어 있어도 그 삼각형의 보호 요구가 반영된다. (§4, p. 4)

![[Unreal/ConResizeAsia-assets/figure-07.png]]

*연료 탱크와 보호 격자. 왼쪽은 모델과 격자를 함께 보여 준다. 오른쪽은 격자를 따로 보여 준다.*

![[Unreal/ConResizeAsia-assets/figure-05.png]]

*전화기를 감싼 보호 격자의 단면. 왼쪽은 변형 전이다. 오른쪽은 변형 후다. 변형 후에는 셀의 폭이 위치에 따라 달라진다.*

**여기까지 계산한 값은 셀의 취약도이다.** 예를 들어 눈금판이 있는 셀의 취약도가 높다고 해도, 그 셀을 정확히 몇 배 늘릴지와 격자 꼭짓점을 어디로 옮길지는 아직 정해지지 않았다. 목표 크기를 만족하면서 이 두 값을 정하는 과정이 다음 절이다.

## 4. 셀의 스케일과 격자 꼭짓점 위치를 구하는 방법

이 논문에서 **최적화**는 반드시 지켜야 하는 조건을 만족하면서, 줄이고 싶은 차이의 합이 가장 작아지는 값을 계산하는 과정이다. 예를 들어 **모델 전체 폭을 목표값에 맞추는 것**은 반드시 지켜야 할 조건이다. **눈금판이 찌그러지는 정도**와 **이웃 셀의 스케일 차이**는 가능한 한 줄이고 싶은 값이다. 수식에서는 줄이고 싶은 차이를 **비용**으로 표현한다.

이 계산을 두 단계로 진행한다. **1단계에서는 각 셀의 축별 목표 스케일을 구한다. 2단계에서는 그 스케일을 참고해 공유 격자 꼭짓점의 최종 위치를 구한다.** 두 셀이 같은 모서리를 공유하면 서로 원하는 길이가 다를 수 있으므로, 2단계에서 실제 격자 좌표를 함께 결정한다.

### 1단계 · 각 셀이 축마다 얼마나 늘어날지 결정한다 (§5.1)

이 단계에서 구하는 값은 각 셀의 **가로·세로·깊이 스케일**이다. 예를 들어 가로 스케일 1.5는 해당 셀의 가로 길이를 원래의 1.5배로 만들겠다는 뜻이다.

**먼저 축별 기준값을 정한다.** 모델 전체의 가로 스케일이 1.5라고 가정한다. 가로 방향 취약도가 0이면 그 셀의 기준값은 1.5이다. 취약도가 1이면 기준값은 1이다. 취약도가 0.5이면 중간값인 1.25가 된다.

$$
	ilde{s}_c^u=	heta_c^u+(1-	heta_c^u)S_u
$$

> **셀의 해당 축 기준 배율** = (셀의 해당 축 취약도 × 1) + [(1 − 셀의 해당 축 취약도) × 모델 전체의 해당 축 목표 배율]

**다음으로 세 조건을 함께 적용한다.**

| 조건 | 계산이 줄이거나 맞추는 것 |
| --- | --- |
| 비율 비용 $F_m$ | 셀의 축별 스케일 비율이 기준 비율에서 벗어나는 정도를 줄인다. 예를 들어 가로와 세로의 기준값이 모두 1이면, 실제 스케일이 둘 다 1.2여도 가로와 세로의 비율은 유지된다. 두 축이 모두 취약할수록 이 비용을 크게 반영한다. |
| 호환성 비용 $F_c$ | 공유 면에 평행한 두 축에서 이웃 셀의 스케일 차이를 줄인다. 예를 들어 위 셀과 아래 셀이 가로 모서리를 공유하면 두 셀의 가로 스케일을 가능한 한 비슷하게 맞춘다. |
| 전체 치수 제약 | 축 방향으로 늘어선 셀들의 길이를 합쳤을 때 목표 길이에 도달하도록 한다. 각 축에 평행한 모든 셀 열에 이 조건을 적용한다. |

비율 비용과 호환성 비용에는 차이가 조금 남을 수 있다. 전체 치수 제약은 반드시 충족해야 한다. 이 조건 아래에서 논문은 $F_m+rac{4}{3}F_c$를 가장 작게 만드는 셀별 스케일을 구한다.

### 2단계 · 공유 격자 꼭짓점의 좌표를 결정한다 (§5.2)

1단계가 끝나도 **같은 모서리의 목표 길이**가 양쪽 셀에서 다를 수 있다. 위 셀의 목표 폭이 12이고 아래 셀의 목표 폭이 14라면, 실제 공유 모서리에는 길이 하나만 줄 수 있다. 2단계에서는 각 셀이 공유하는 꼭짓점을 함께 옮겨 실제 격자를 만든다.

| 조건 | 꼭짓점의 위치에 주는 영향 |
| --- | --- |
| 스케일 보존 비용 $F_p$ | 실제 모서리 길이를 1단계에서 계산한 목표 길이에 가깝게 맞춘다. 취약도가 큰 셀의 목표 길이를 더 강하게 반영한다. |
| 직교성 비용 $F_o$ | 원래 세로였던 모서리가 옆으로 기울어지는 정도를 줄인다. 예를 들어 세로 모서리의 양 끝은 가로 좌표가 같을수록 세로 방향을 유지한다. |
| 경계 조건 | 바깥 경계면을 목표 치수에 맞는 위치에 둔다. |

논문은 세 축의 좌표를 각각 계산한다. 바깥 경계를 고정한 상태에서 $F_p+F_o$를 줄여 내부 격자 꼭짓점의 좌표를 구한다.

**마지막으로 메시 정점을 옮긴다.** 원래 셀의 가운데에 있던 정점은 변형된 셀에서도 가운데에 놓인다. 나머지 정점도 원래 셀 안에서 차지하던 상대 위치를 사용해 옮긴다. 이 과정이 보간이다.

## 5. 결과와 한계

### 자동차와 카메라 비교

![[Unreal/ConResizeAsia-assets/figure-04.png]]

*왼쪽부터 원본, 전역 비균일 스케일, 기존 형상 보존 변형, 논문의 방법. 카메라의 세 번째 결과에서 휘어진 부분을 비교한다. 저자는 전단을 일부 허용하면 원치 않는 굽힘을 줄일 수 있다고 설명한다.*

### 연료 탱크를 2배 늘리기

![[Unreal/ConResizeAsia-assets/figure-08.png]]

*위는 전역 비균일 스케일이다. 아래는 논문의 방법이다. 확대된 끝부분과 연결부의 모양을 비교한다.*

### 등롱의 테두리 보호

![[Unreal/ConResizeAsia-assets/figure-14.png]]

*왼쪽부터 원본, 전역 비균일 스케일, 자동 결과, 취약도를 수정하는 화면, 수정 후 결과. 자동 결과에서 늘어난 테두리를 확인한다. 사용자가 그 영역의 취약도를 높이면 테두리 모양이 개선된다.*

논문의 실험에서 시계의 초기화는 8.7초, 리사이징은 5.8초다. 연료 탱크는 각각 0.8초, 0.4초다. 실험 장비는 Pentium 4 3.0 GHz다. 같은 스케일 축과 격자 해상도에서 배율만 바꾸면 초기화 결과를 다시 쓸 수 있다. (§6, pp. 7–8)

취약도는 표면의 기하 정보를 사용한다. 등롱의 테두리처럼 설계 의도에 따라 보호해야 할 부분에는 사용자의 입력이 필요할 수 있다. 정밀한 곡률이나 부품 사이의 공학적 제약을 보존하려면 추가 정보와 별도의 검증이 필요하다. (§6, p. 8)

## 6. 2D 실습

[비교 실습 열기](ConResizeAsia-demo.html). 로컬 HTML 파일을 브라우저에서 열면 오프라인으로 동작한다.

1. 목표 폭을 1.50배로 설정한다.
2. 두 그림의 눈금판을 비교한다.
3. 가운데 보호를 0%로 낮춘다.
4. 가운데 보호를 100%로 올린다.
5. 가운데와 양옆의 가로 배율이 어떻게 달라지는지 확인한다.

실습은 같은 높이에서 폭을 세 구간으로 나누는 2D 예제다. 보호가 강할수록 가운데 배율이 1에 가까워진다. 양옆의 배율은 목표 폭을 맞추도록 함께 변한다. 사용자가 보호 위치를 지정한다. 논문의 취약도 계산과 3D 최적화는 위의 원문 절에서 확인할 수 있다.

---

삽입 그림 출처는 원문 PDF의 그림 1, 4–8, 14다. PDF에서 그림 영역을 잘라 사용했다.

한국어 학습 노트에 ASD-STE100의 짧은 문장, 일관된 용어, 단계당 한 동작 원칙을 적용했다. [ASD-STE100 Issue 9](https://www.asd-ste100.org/assets/files/ASD-STE100_ISSUE9.pdf)

## 7. 프로그래머용 의사코드

입력은 삼각형 메시, 리사이징 축, 격자 해상도, 목표 배율이다. 목표 배율 (1.5, 1, 1)은 X 방향의 폭만 1.5배로 만든다는 뜻이다. 계산은 리사이징 좌표계에서 수행한다.

### 준비와 메시 변형

~~~text
function prepare(mesh, axes, gridResolution):
    meshInAxes = expressMeshInAxes(mesh, axes)
    grid = buildGridAround(meshInAxes.bounds, gridResolution)
    hits = findTrianglesIntersectingEachCell(meshInAxes, grid)
    bindings = bindVerticesToCells(meshInAxes, grid)  # 셀 번호, 상대 좌표 (u, v, w)
    protection = measureProtection(meshInAxes, hits)
    return { axes, grid, bindings, protection }

function resize(prepared, targetScale, userOverrides):
    protection = copyWithOverrides(prepared.protection, userOverrides)
    cellScales = solveCellScales(prepared.grid, protection, targetScale)
    corners = solveGridCorners(prepared.grid, protection, cellScales, targetScale)

    for vertex in prepared.bindings:
        binding = prepared.bindings[vertex]
        p = trilinearInterpolate(corners[binding.cell], binding.uvw)
        output[vertex] = convertBackToMeshSpace(p, prepared.axes)

    return output
~~~

정점의 소속 셀과 상대 좌표는 원본 메시에서 구한다. 목표 배율만 달라지면 준비 결과를 재사용한다. 보간은 변형된 셀의 여덟 꼭짓점을 사용한다.

### 취약도 계산

~~~text
function measureProtection(mesh, hits):
    neighbors = findFacesSharingEdges(mesh)
    protection = zeros(cellCount, 3)

    for axis in [X, Y, Z]:
        for face in mesh.faces:
            raw[face] = abs(dot(face.unitNormal, axis))

        for face in mesh.faces:
            smooth[face] = weightedAverageOfFaceAndNeighbors(
                raw, face, neighbors, normalSimilarity, sharedEdgeLength)

        curvature = estimateFaceCurvatureAlongAxis(
            mesh, axis, splitAtSharpCreases = true)

        for cell in hits:
            for face in hits[cell]:
                s = clampAndNormalize(smooth[face], maximum = 0.1)
                k = clampAndNormalize(curvature[face], maximum = 1 / (3 * mesh.boundsDiagonal))
                score = s * (0.0001 + k)
                protection[cell, axis] = max(protection[cell, axis], score)

    return protection
~~~

이웃 평균은 처음 구한 투영값 배열을 읽고 결과는 별도 배열에 저장한다. 원문은 법선 유사도와 공유 변 길이를 가중치의 근거로 제시한다. 두 요소를 결합하는 식은 구현에서 결정한다.

### 1단계 · 셀별 목표 스케일

~~~text
function solveCellScales(grid, protection, targetScale):
    create unknown scale[cell, axis]

    for cell in grid:
        for axis in [X, Y, Z]:
            p = protection[cell, axis]
            reference[cell, axis] = p + (1 - p) * targetScale[axis]

        for (u, v) in [(X, Y), (Y, Z), (X, Z)]:
            weight = max(min(protection[cell, u], protection[cell, v]), 0.0001)
            difference = scale[cell, u] / reference[cell, u]
                       - scale[cell, v] / reference[cell, v]
            addSquaredError(weight, difference)

    for (c, d, sharedFace) in grid.neighborPairs:
        for axis parallel to sharedFace:
            weight = (4 / 3) * surfaceWeight(c) * surfaceWeight(d)
            addSquaredError(weight, scale[c, axis] - scale[d, axis])

    for axis in [X, Y, Z]:
        for row parallel to axis:
            require sum(originalCellLength(c, axis) * scale[c, axis] for c in row)
                == originalRowLength(row) * targetScale[axis]

    return solveConstrainedLeastSquares()
~~~

여기서 셀 스케일은 배율이다. 셀 열의 길이는 원래 셀 길이에 배율을 곱한 뒤 합한다. 표면과 교차하는 셀의 가중치는 1이고, 표면과 교차하지 않는 셀의 가중치는 0.1이다. 제곱 비용은 가능한 한 줄이고, 전체 길이 제약은 반드시 충족한다.

### 2단계 · 공유 격자 꼭짓점 위치

~~~text
function solveGridCorners(grid, protection, scale, targetScale):
    for axis in [X, Y, Z]:
        create unknown coordinate[gridVertex]
        fixOuterPlanesToTargetSize(axis, targetScale[axis])

        for cell in grid:
            for edge (a, b) parallel to axis, ordered from low to high:
                desiredLength = originalLength(edge) * scale[cell, axis]
                addSquaredError(protection[cell, axis],
                                coordinate[b] - coordinate[a] - desiredLength)

            for edge (a, b) perpendicular to axis:
                addSquaredError(surfaceWeight(cell), coordinate[b] - coordinate[a])

        result[axis] = solveLeastSquares()

    return combineXYZ(result)
~~~

1단계의 출력은 셀마다 세 개의 목표 배율이다. 2단계의 출력은 격자 꼭짓점마다 하나의 공유 위치이다. 같은 모서리를 여러 셀이 공유하므로, 각 셀이 제안한 길이를 비용에 반영하고 실제 모서리 위치는 한 번만 결정한다.

**Unreal 모듈 배치.** SmartMeshResizerCore는 격자, 취약도, 최적화, 정점 보간을 담당한다. SmartMeshResizerEditor는 Static Mesh 선택, 목표 치수와 보호 영역 입력, 미리보기, 새 에셋 저장을 담당한다.
