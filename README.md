# AR-HISTORY
Berkat anda saya bukan siapa-siapa
# clone repo kamu
git clone https://github.com/DevinAr12/AR-HISTORY.git
cd AR-HISTORY
# bikin 10 commit otomatis
for i in {1..10}
do
  echo "Commit ke-$i" >> commits.txt
  git add commits.txt
  git commit -m "Auto commit ke-$i"
done
# kirim ke GitHub
git push origin main
comnit ke 4
comnit ke 5
