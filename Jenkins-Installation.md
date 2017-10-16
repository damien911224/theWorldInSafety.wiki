### Jenkins

<strong>참조 사이트</strong>
* https://wiki.jenkins.io/display/JENKINS/Installing+Jenkins+on+Ubuntu

<strong>Installation</strong>

```python
wget -q -O - https://pkg.jenkins.io/debian/jenkins-ci.org.key | sudo apt-key add -
sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
sudo apt-get update
sudo apt-get install jenkins
```
<strong>Upgrade</strong>

```python
sudo apt-get update
sudo apt-get install jenkins
```

<strong>Port 8080으로 접속 (127.0.0.1:8080) </strong>

<strong> Unlock Jenkins 화면 확인 후 다음 명령어로 pwd 확인</strong>
```python
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```
<strong>Install suggested plugins 선택</strong>

