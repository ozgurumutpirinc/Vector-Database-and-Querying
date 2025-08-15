# Vector-Database-and-Querying

<h2>Proje Adımları</h2>

1) Kaggle'dan indirdiğim dataset'i temizledim.
2) İçerik sütunu haricindeki sütunları metadata olarak atadım
3) langchain_community kütüphanesini kullanarak 'all-MiniLM-L6-v2' modelini kurdum ve veri setimi chroma vektör veri tabanına aktarıp kaydettim.
4) Bir sorgu cümlesi ve SQL benzeri bir filtreleme kullanarak yaptığım sorguya en iyi karşılık olan belli sayıda(k = 5 tercih ettim) cümleyi yazdırdım.
