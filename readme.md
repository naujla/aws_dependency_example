

---

# **Terraform `depends_on` — Examples**

Terraform normally understands resource ordering automatically, but sometimes you need to **force an explicit dependency**.  
That’s where `depends_on` comes in.

Below are the most common and useful patterns.

---

## 🟦 **1. Basic Resource‑to‑Resource Dependency**

Force a subnet to wait until the VPC is created:

```hcl
resource "aws_subnet" "public" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.1.0/24"
  availability_zone = "us-east-1a"

  depends_on = [
    aws_vpc.main
  ]
}
```

Terraform already knows the subnet depends on the VPC because of `vpc_id`,  
but this is useful when the dependency is **not obvious**.

---

## 🟦 **2. Route Table Depends on Internet Gateway**

This is a very common real‑world example:

```hcl
resource "aws_route_table" "public_rt" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.igw.id
  }

  depends_on = [
    aws_internet_gateway.igw
  ]
}
```

Useful when Terraform tries to create the route before the IGW is ready.

---

## 🟦 **3. Subnet Route Table Association Depends on Route Table**

```hcl
resource "aws_route_table_association" "public_assoc" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public_rt.id

  depends_on = [
    aws_route_table.public_rt
  ]
}
```

This prevents Terraform from associating the subnet before the route table exists.

---

## 🟦 **4. Module‑to‑Module Dependency**

If you want one module to wait for another:

```hcl
module "network" {
  source = "./modules/network"
}

module "ec2" {
  source = "./modules/ec2"

  depends_on = [
    module.network
  ]
}
```

This is the cleanest way to enforce ordering between modules.

---

## 🟦 **5. Resource Depends on Multiple Resources**

```hcl
resource "aws_instance" "app" {
  ami           = var.ami
  instance_type = "t3.micro"
  subnet_id     = aws_subnet.private.id

  depends_on = [
    aws_security_group.app_sg,
    aws_iam_role.app_role
  ]
}
```

Terraform will not create the EC2 instance until **both** the SG and IAM role exist.

---

## 🟦 **6. Using `depends_on` Inside a Module (Advanced)**

Inside a module, you can force ordering between internal resources:

```hcl
resource "aws_nat_gateway" "nat" {
  allocation_id = aws_eip.nat.id
  subnet_id     = aws_subnet.public.id

  depends_on = [
    aws_internet_gateway.igw
  ]
}
```

This ensures the NAT gateway waits for the IGW.

---

# **Short README Section (Copy‑Ready)**

If you want to include this in a README.md, here’s a polished version:

---

## **Terraform `depends_on`**

Terraform automatically builds a dependency graph based on resource references.  
However, when a dependency is **not obvious**, you can explicitly define it using `depends_on`.

### **Example: Route Table Depends on Internet Gateway**

```hcl
resource "aws_route_table" "public_rt" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.igw.id
  }

  depends_on = [
    aws_internet_gateway.igw
  ]
}
```

### **Example: Module Depends on Another Module**

```hcl
module "ec2" {
  source = "./modules/ec2"

  depends_on = [
    module.vpc
  ]
}
```

Use `depends_on` when:

- Terraform tries to create resources in the wrong order  
- A resource must wait for another resource to finish  
- Modules must be deployed sequentially  

---


