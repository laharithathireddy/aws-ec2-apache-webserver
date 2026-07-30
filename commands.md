# Linux Commands Used

## Update packages

```bash
sudo yum update -y
```

## Install Apache

```bash
sudo yum install httpd -y
```

## Start Apache

```bash
sudo systemctl start httpd
```

## Enable Apache

```bash
sudo systemctl enable httpd
```

## Check Apache

```bash
sudo systemctl status httpd
```

## Create Website

```bash
echo "<h1>Hello from AWS EC2</h1>" | sudo tee /var/www/html/index.html
```
