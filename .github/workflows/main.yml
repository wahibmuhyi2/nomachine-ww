#!/bin/bash

function goto() {
    label=$1
    cd 
    cmd=$(sed -n "/^:[[:blank:]]*${label}/{:a;n;p;ba;}" $0 | grep -v '^:[[:blank:]]*')
    eval "$cmd"
    exit
}

: ngrok
clear
echo "Go to: https://dashboard.ngrok.com/get-started/your-authtoken"
read -p "Paste Ngrok Authtoken: " CRP

# Tambahkan Authtoken ke config
./ngrok config add-authtoken $CRP 

clear
echo "Repo: https://github.com/kmille36/Docker-Ubuntu-Desktop-NoMachine"
echo "======================="
echo "choose ngrok region (for better connection)."
echo "======================="
echo "us - United States (Ohio)"
echo "eu - Europe (Frankfurt)"
echo "ap - Asia/Pacific (Singapore)"
echo "au - Australia (Sydney)"
echo "sa - South America (Sao Paulo)"
echo "jp - Japan (Tokyo)"
echo "in - India (Mumbai)"
read -p "choose ngrok region: " CRP

# Jalankan ngrok TCP tunnel di background
./ngrok tcp --region $CRP 4000 &>/dev/null &
sleep 2

# Cek apakah ngrok berhasil jalan
if curl --silent --show-error http://127.0.0.1:4040/api/tunnels > /dev/null 2>&1; then 
    echo "Ngrok Tunnel Created Successfully!"
else 
    echo "Ngrok Error! Please try again!" 
    sleep 2 
    goto ngrok
fi

# Jalankan Docker NoMachine container
docker run --rm -d --network host --privileged \
  --name nomachine-xfce4 \
  -e PASSWORD=123456 \
  -e USER=user \
  --cap-add=SYS_PTRACE \
  --shm-size=1g \
  thuonghai2711/nomachine-ubuntu-desktop:windows10

clear
echo "NoMachine: https://www.nomachine.com/download"
echo "============================"
echo "Done! NoMachine Connection Info:"
echo -n "Ngrok Address: "

# Menampilkan public_url dari ngrok
curl --silent http://127.0.0.1:4040/api/tunnels | grep -oE 'tcp://[0-9a-zA-Z\.]+:[0-9]+'

echo "User: user"
echo "Password: 123456"
echo
echo "⚠️  VM can't connect? Restart Cloud Shell then Re-run script."

# Animasi waktu jalan
seq 1 43200 | while read i; do 
  echo -en "\r Running .     $i s /43200 s"; sleep 0.1
  echo -en "\r Running ..    $i s /43200 s"; sleep 0.1
  echo -en "\r Running ...   $i s /43200 s"; sleep 0.1
  echo -en "\r Running ....  $i s /43200 s"; sleep 0.1
  echo -en "\r Running ..... $i s /43200 s"; sleep 0.1
  echo -en "\r Running     . $i s /43200 s"; sleep 0.1
  echo -en "\r Running  .... $i s /43200 s"; sleep 0.1
  echo -en "\r Running   ... $i s /43200 s"; sleep 0.1
  echo -en "\r Running    .. $i s /43200 s"; sleep 0.1
  echo -en "\r Running     . $i s /43200 s"; sleep 0.1
done
