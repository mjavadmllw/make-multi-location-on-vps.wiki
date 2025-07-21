

# ❓ Frequently Asked Questions (FAQ)

## 🔹 General Questions

### **Q1: What is the purpose of this setup?**  
A: This configuration allows you to route your traffic through multiple geographic locations on a single VPS using Warp+ (Cloudflare) and Psiphon proxies, useful for:  
- Bypassing geo-restrictions  
- IP rotation  
- Enhanced privacy  

### **Q2: Is this legal?**  
A: Yes, but check your local laws. Using proxies/VPNs may violate terms of service of some platforms.

---

## 🔹 Installation Issues

### **Q3: Getting "Permission denied" errors**  
✅ Solution:  
```bash
chmod +x warp-plus/warp-plus  # Make executable
sudo setcap CAP_NET_BIND_SERVICE=+eip /root/warp-plus/warp-plus  # Allow binding to ports
```

### **Q4: Service fails to start (systemctl status shows errors)**  
✅ Debug steps:  
1. Check logs:  
   ```bash
   journalctl -u warp-plus.service -xe
   ```  
2. Verify binary path in service file matches your install location.

---

## 🔹 Configuration

### **Q5: How to add more countries?**  
Edit the service file (e.g., for Germany):  
```ini
ExecStart=/root/warp-plus/warp-plus -4 --scan --cfon --country DE --bind 127.0.0.1:9091
```
➡️ [Full country code list](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2)

### **Q6: Can I use both Warp+ and Psiphon simultaneously?**  
Yes! They run on different ports:  
- `9091`: Warp+ + Psiphon (combined)  
- `9092`: Warp-only  
- `1081`: Psiphon-only  

---

## 🔹 Performance

### **Q7: Why is the speed slow?**  
Free tier limitations:  
- Warp+ free servers are congested  
- Psiphon has bandwidth throttling  
💡 **Tip:** Try different countries (less popular = faster).

### **Q8: How to monitor resource usage?**  
```bash
htop  # CPU/RAM
iftop  # Network bandwidth
watch -n 1 'ss -tulnp | grep "9091\|1081"'  # Port activity
```

---

## 🔹 Troubleshooting

### **Q9: "curl" command shows no internet**  
1. Verify services are running:  
   ```bash
   systemctl status warp-plus psiphon
   ```  
2. Test raw proxy connection:  
   ```bash
   curl --socks5 127.0.0.1:9091 ifconfig.me
   ```

### **Q10: Ports not accessible externally**  
Configure firewall (UFW example):  
```bash
sudo ufw allow 9091/tcp
sudo ufw allow 1081/tcp
```

---

## 🔹 Advanced

### **Q11: How to make this persistent after reboot?**  
All systemd services auto-start if enabled (you already did this with `systemctl enable`).

### **Q12: Can I automate country switching?**  
Yes! Create a cron job (example for hourly rotation):  
```bash
crontab -e
```
Add:  
```ini
0 * * * * sed -i 's/--country [A-Z]\{2\}/--country $(shuf -n1 -e DE FR US JP)/' /etc/systemd/system/warp-plus.service && systemctl restart warp-plus
```

---

**📌 Pro Tip:**  
To update this FAQ, edit the Wiki page directly on GitHub. Contributors can suggest improvements via Pull Requests!

> ⚠️ **Warning:** Free services may change/block endpoints unexpectedly. Monitor your setup regularly.