THIS IS ONLY A RE-PUBLICATION/DIFFUSION OF PREVIOUSLY WIDELY DIFFUSED/LEAKED DATA 
THE GITHUB ACCOUNT OWNER IS NOT RESPONSIBLE FOR THE LEAK .
 
 
 
 
 
 CADASTRE BACKUP EXTRACTS - FILE GUIDE
Output folder: D:\d

Sources:
  D:\BDD GC\BDD GC\acadastre_18_07_2022.bak -> database Cadastre_20220718 (backup finished 2022-07-18)
  D:\BDD GC\BDD GC\Cadastre_02_11_2022.bak -> database Cadastre (backup finished 2022-11-02)
  D:\cadastre_Img_2023\cadastre_Img_2023.bak -> database Cadastre_Img_2023 (backup finished 2023-05-10)

Curated extracts:
  cadastre_2022-07-18_useful.txt: selected names, person, property, location, contact, account, document and record-reference fields from 61 tables (529 selected columns, 740,685 rows).
  cadastre_2022-11-02_useful.txt: same categories from 61 tables (529 selected columns, 766,455 rows).
  cadastre_2023-05-10_useful.txt: selected metadata from Temp_Img (4 rows). Arrival/departure image metadata is in the binary index.
  credential-candidates.txt: full rows for tables with credential/account-like fields. Contains raw MP fields and other account context; values are included because requested.
  table-column-index.csv: schema inventory for all tables and columns across the three snapshots.

Credential findings (field names only here; values are in credential-candidates.txt):
  2022-07-18: dbo.Agent (N_Util, MP, type_user, IP, user_default, session, MP_Check); dbo.DCW (IP, MP); dbo.Wilaya (ip, MP).
  2022-11-02: same three tables and fields.
  2023-05-10: no credential/account-like columns found.
  Agent.MP has 101 nonempty unique values in July and 122 in November, all 32 characters long. DCW.MP and Wilaya.MP have one value each, 7 characters long. Agent.MP values are not 32-character hex strings. The field contents may still be passwords, encoded values or application-specific codes; the dump preserves them as stored.

Contact and path findings:
  DCW.Email: 1 nonempty value in each 2022 snapshot. Personne.Email: no nonempty values. Personne.Tel: 283 nonempty values in July and 287 in November.
  Commune.Chemin and Commune.Chemin_g: 57 nonempty values each in both 2022 snapshots. Wilaya.Chemin_CCD and the sampled reception/section phone fields are empty.
  No columns are named URL/URI/HTTP. The identified Chemin fields contain no http://, https:// or www. markers; their values are included in the curated extracts.

Binary and image findings:
  The two 2022 databases have no binary/image columns.
  The 2023 database has 3 varbinary(max) image columns and 7902 image rows, totaling 2165358789 bytes.
  dbo.Arrivee_Img.img: 7735 rows, 2121903678 bytes, formats JPEG=7735.
  dbo.Depart_Img.img: 163 rows, 42286723 bytes, formats JPEG=163.
  dbo.Temp_Img.img: 4 rows, 1168388 bytes, formats JPEG=4.
  2023-05-10-binary-assets.jsonl contains the database-side image metadata index. Actual image files are exported to D:\d\images_2023-05-10, with one JPEG per row; image-export-index.csv maps each filename to its row and link fields and includes byte sizes and SHA-256 hashes.
  Likely image references by matching column names: Arrivee_Img.Num_A -> Arrivee.Num_A; Depart_Img.Num_D -> Depart.Num_d; Temp_Img.Agent -> an agent field. These are naming-based links; none of the three databases declares foreign-key constraints.

Handling note: these files contain personal information and raw account/password candidates. Keep a very restricted usage if these data . 


