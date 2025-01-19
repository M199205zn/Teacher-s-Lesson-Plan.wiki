### **LAN Demonstration**

```plaintext
[PC1] ---- [Switch] ---- [Server]
[PC2]      |          |
[Printer]  [PC3]     [Router]
```
---
### **Explanation of Diagram: Basic Wired LAN**

This diagram illustrates a **Basic Wired Local Area Network (LAN)**, showcasing how devices are interconnected using Ethernet cables for communication within a small, confined space such as an office or a home.

---

### **Key Components and Their Roles**

1. **Personal Computers (PC1, PC2, PC3):**
   - These are the client devices that users interact with.  
   - In the LAN, these computers are connected to the **Switch** via Ethernet cables to access shared resources or communicate with one another.

2. **Switch:**
   - A central device that connects all the devices in the LAN.  
   - It uses packet-switching to forward data between connected devices based on their MAC (Media Access Control) addresses.  
   - In this setup, all communication between devices passes through the switch.

3. **Server:**
   - A powerful computer that provides centralized resources or services, such as file storage, applications, or databases, to all connected devices.  
   - Example: A library’s database server stores the inventory of books and allows patrons to search for available titles.

4. **Printer:**
   - A shared resource connected to the switch, enabling all users in the LAN to print documents without needing individual printers.

5. **Router:**
   - The router connects the LAN to external networks (like the internet).  
   - It assigns IP addresses to all devices in the LAN, enabling communication outside the local network.

6. **Internet:**
   - This is the global network that the LAN connects to via the router.  
   - Example: Users in the LAN can browse websites or access cloud services.

7. **Ethernet Cables:**
   - These cables physically connect all devices to the switch and router, ensuring high-speed and reliable communication.

---

### **Data Flow in the LAN**

- **Within the LAN:**  
  If **PC1** sends a file to **PC2**, the data packet is sent to the **Switch**, which forwards it directly to **PC2** without involving the router or the internet.

- **Accessing the Internet:**  
  If **PC1** wants to access a website, the data packet is forwarded by the **Switch** to the **Router**, which then communicates with the **Internet**.

---

### **Advantages of This Setup**

1. **Centralized Management:**  
   - The switch simplifies communication by connecting all devices in one place.  

2. **Resource Sharing:**  
   - The server and printer can be accessed by multiple users simultaneously, reducing costs.

3. **High Speed and Reliability:**  
   - Wired connections via Ethernet cables offer low latency and high-speed data transfer.

4. **Security:**  
   - Since it's a local network, data stays within the LAN unless routed to the internet.

---
### **Wireless LAN (WLAN)**
- **Setup**: Devices like laptops, smartphones, and tablets connect to an access point (AP) wirelessly.  
```plaintext
[Laptop] ))))    [Access Point] ---- [Router] ---- [Internet]
[Smartphone]  )))         |
[Printer]     ))))      [Server]
```
---
### **VLAN**

```plaintext
[PC1 - VLAN 1] ---- [Switch] ---- [Router] ---- [Internet]
[PC2 - VLAN 1]        |         |
[PC3 - VLAN 2]       [Server]
[PC4 - VLAN 2]
```