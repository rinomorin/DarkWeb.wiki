---

### 1. The Acme Router (The "Edge")
* **ID:** `QiXnYU5vA6HxwaLPKeUG-296`
* **Role:** This is your **WAN Gateway**.
* **Location:** It sits at the very top of your network chain. It is the target for traffic coming from **External VIP Clients**.
* **Identification:** In your XML, it is styled with the `mxgraph.aws4.router` shape and a light grey (`#f5f5f5`) fill.

### 2. The Home Router (The "Middle Man")
* **ID:** `QiXnYU5vA6HxwaLPKeUG-297`
* **Role:** Bridges the `Home_Net`.
* **Connection:** It points "upstream" to the **Acme Router**. This is where your House and Mobile clients live.

### 3. The Lab Router (The "Lab Gateway")
* **ID:** `QiXnYU5vA6HxwaLPKeUG-298`
* **Role:** Bridges the `Provider_Net`.
* **Connection:** It points "upstream" to the **Home Router**. This router is the gateway specifically for your Lab environment and the NUC host.

---
<img src="https://github.com/user-attachments/assets/14792320-54f8-4f52-8d1b-763668a5be79" width="80%" />


---
### Summary of the Flow
If a packet travels from your Lab to the Internet, it follows this path:
**Lab Router** $\rightarrow$ **Home Router** $\rightarrow$ **Acme Router** $\rightarrow$ **WAN**.
