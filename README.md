# Graph-DB-Reasoner-HermiT_RumahSakit
Implementasi ontologi domain Rumah Sakit menggunakan Protégé dan Neo4j dengan analisis refactoring graph di level ontologi.

# Ontology-Based Refactoring: Domain Rumah Sakit

## Deskripsi
Proyek ini mengimplementasikan konsep refactoring graph di level ontologi 
pada domain Rumah Sakit menggunakan Protégé (OWL) dan Neo4j (Graph Database).

## Studi Kasus
Domain Rumah Sakit dengan entitas:
- **Dokter** (DrBudi, DrAnisa)
- **Pasien** (PasienAli, PasienSari)
- **Obat** (Amoxicillin, Paracetamol)
- **Penyakit** (Demam, Flu)
- **Resep** (Resep1, Resep2) ← intermediate node hasil refactoring

## Jenis Refactoring
1. **Property menjadi Label** → atribut namaDokter, namaPasien, 
   namaObat, spesialisasi diubah menjadi Data Property
2. **Relationship menjadi Lebih Spesifik** → meresepkan dipecah 
   menjadi meresepkanAntibiotik dan meresepkanAnalgesik
3. **Property menjadi Intermediate Node** → class Resep ditambahkan 
   sebagai node perantara antara Dokter, Pasien, dan Obat

## Teknologi
- Protégé 5.6.9 (OWL Ontology Editor)
- HermiT Reasoner 1.4.3
- Neo4j Desktop 2.1.3
- Python 3.13
- owlready2, neo4j, rdflib

## Struktur File
├── demo_rumahsakit_ontology.py   # Script utama Python
├── rumahsakit_before.rdf         # Ontologi sebelum refactoring
├── rumahsakit_after.rdf          # Ontologi sesudah refactoring
├── requirements.txt              # Dependencies Python
└── README.md                     # Dokumentasi proyek

## Cara Menjalankan

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Jalankan Neo4j
Pastikan Neo4j sudah running di `bolt://localhost:7687`

### 3. Sesuaikan konfigurasi
Edit file `demo_rumahsakit_ontology.py`:
```python
NEO4J_PASSWORD = "password_kamu"
```

### 4. Jalankan program
```bash
python demo_rumahsakit_ontology.py
```

## Hasil
| | Sebelum Refactoring | Sesudah Refactoring |
|---|---|---|
| Nodes | 8 | 10 |
| Relationships | 12 | 19 |
| Classes | 7 | 8 |
| Object Properties | 4 | 9 |

## Query Neo4j Browser
```cypher
// Graph sebelum refactoring
MATCH (n {source: 'before_refactoring'})-[r]->(m)
RETURN n, r, m

// Graph sesudah refactoring
MATCH (n {source: 'after_refactoring'})-[r]->(m)
RETURN n, r, m
```

## Author
Virli Nasyila Putri — Pemodelan Data 2026
