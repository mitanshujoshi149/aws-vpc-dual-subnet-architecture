# Test Cases

Run these checks after finishing the [deployment guide](step-by-step-deployment.md).

## 1. RDP to the public instance

**Action:** From your computer, connect to `public-ec2` with RDP using its public IP.

**Expected result:** The Windows login screen appears and you can sign in.

## 2. Internet access from the public instance

**Action:** On `public-ec2`, open a website or run:

```
ping google.com
```

**Expected result:** The site responds. Traffic goes out through the Internet Gateway.

## 3. RDP from the public instance to the private instance

**Action:** On `public-ec2`, connect to `private-ec2` with RDP using its private IP.

**Expected result:** The login screen appears and you can sign in. If it times out, check that `dual-subnet-sg` allows port 3389 from itself.

## 4. Internet access from the private instance

**Action:** On `private-ec2`, open a website or run:

```
ping google.com
```

**Expected result:** The site responds, even though the instance has no public IP. Traffic goes out through the NAT Gateway.

To confirm the path, open a "what is my IP" page on `private-ec2`. It should show the Elastic IP of the NAT Gateway.

## 5. Direct access to the private instance

**Action:** From your computer, try to connect to `private-ec2` with RDP.

**Expected result:** The connection fails. The instance has no public IP and its subnet has no route to the Internet Gateway.

## 6. Security group rules

**Action:** Check the inbound rules of `dual-subnet-sg`.

**Expected result:** RDP (3389) is allowed only from your public IP and from `dual-subnet-sg` itself. It is not open to `0.0.0.0/0`.

## 7. Route table associations

**Action:** Check the routes and subnet associations of both route tables.

**Expected result:**

- `public-rt` is associated with `public-subnet` and routes `0.0.0.0/0` to the Internet Gateway.
- `private-rt` is associated with `private-subnet` and routes `0.0.0.0/0` to the NAT Gateway.

## Summary

| Test | Expected result |
|---|---|
| RDP to the public instance | Connects |
| Internet from the public instance | Works |
| RDP from public to private instance | Connects |
| Internet from the private instance | Works through NAT |
| Direct RDP to the private instance | Blocked |
| Security group rules | RDP only from your IP and the group itself |
| Route table associations | Match the design |
