# 機械臂動力學 Manipulator Dynamics

二連桿平面機械臂的剛體動力學互動教學網站（單一 `index.html`，零外部相依）。

## 功能
- Lagrangian 解析動力學：質量矩陣 M(q)、Coriolis／離心向量 C(q,q̇)q̇、重力向量 G(q)
- 遞迴 Newton–Euler（RNE）：外推運動學、內推力／力矩，與 Lagrangian 即時交叉驗證（差異為浮點誤差等級）
- 計算力矩控制（computed torque）追蹤正弦／末端圓形／定點軌跡，Kp/Kd 可調
- 模型失配實驗：末端 +2 kg 負載（控制器未知）、干擾力矩
- 連桿長度、質量、重力可調；力矩歷史圖、追蹤誤差 RMS、總機械能顯示
- `window.__app` 暴露核心函數（massMatrix / rneInverseDynamics / simulate / freeSwing 等）供測試

## 免責聲明
非營利教育用途之教學模型：剛體、無摩擦、質心在連桿中點。不可直接用於實機控制整定；作者不對使用本工具所生之任何損失負責。
