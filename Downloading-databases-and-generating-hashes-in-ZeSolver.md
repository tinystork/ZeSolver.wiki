### General principle

ZeSolver relies on an ASTAP/HNSKY/Gaia database folder, then builds a separate local index to speed up blind solving. In the interface, the **Database** folder stores the source catalog files, while the **Index root** folder stores the generated index. These two folders must remain separate: the index must not be created inside the database folder, or inside one of its subfolders.  

### 1. Downloading databases from the GUI

Open the **Database** tab. There you will find a **Database folder** field, a **Data sources (HNSKY/ASTAP shards)** area, and a **Downloads** section with the buttons **Add to queue**, **Start all**, **Pause all**, and **Verify hashes**.  

The **Data sources** list currently contains mostly **source pages** pointing to ASTAP/HNSKY and Gaia DR3 resources. The **Open page** and **Copy URL** buttons are there to open or copy those links. When using **Add selected**, ZeSolver only truly adds entries of type **file** to the download queue; entries of type **page** are simply copied to the clipboard. In practice, this list mainly serves as a convenient entry point to the correct download pages.  

To perform an actual download from the GUI, paste one or more **direct file URLs** into the dedicated input area, one URL per line, then click **Add to queue** and afterwards **Start all**. ZeSolver downloads the files over HTTP, shows progress in a table, and lets you pause everything with **Pause all**. If interrupted, the download leaves a partial `.part` file behind, which makes it possible to resume or restart cleanly later.  

### 2. Hash verification

During download, ZeSolver computes a **SHA256** checksum for each file and writes a small `.sha256` sidecar file next to the downloaded file. The **Verify hashes** button rereads the files already present and recomputes their SHA256 values. However, the status **verified** is only shown when an expected checksum was provided when the item was added to the queue. Without an expected checksum, the file is considered **done**, but not **verified**.  

### 3. Organizing the database folder

Once the files are downloaded, place or extract the catalog shards into your **Database folder**. ZeSolver then detects the available catalog families from compatible filenames. The currently recognized families include **d05**, **d20**, **d50**, **d80**, **v50**, and **g05**. These correspond to the Gaia/HNSKY variants supported by the internal reader.  

### 4. Generating the index and hashes

Then go to the **Settings** tab. Fill in:

**ASTAP database**: the folder containing the catalog files
**Index root**: the output folder for the index
Optionally, **Max magnitude**, **Max stars**, and **Max quads** depending on your needs

The GUI also provides several storage options:
**Quad storage**: `.npz (compressed)`, `.npz (store-only ZIP)`, or `quads_<L>/ hashes.npy (mmap)`
**Tile compression**: `NPZ compressed` or `NPZ uncompressed`  

When you click **Build index**, ZeSolver starts converting the catalog tiles into its internal index. This step first writes a `manifest.json` containing the build parameters, the `db_root`, the `mag_cap`, the `max_stars`, the list of levels, and the generated tiles. ZeSolver then builds the quad hash tables for levels **L**, **M**, and **S**. The GUI message explicitly notes that this operation may take several minutes.  

### 5. What gets created on disk

After generation, the **Index root** folder contains the index used by the solver. In practice, ZeSolver writes an index manifest and tile data, then quad/hash tables depending on the selected storage format. The “classic” index format built by the GUI uses a manifest with **L/M/S** levels and their associated quad tables. 

The project also contains a newer blind-index format based on buckets, which writes a `manifest.npz`, `quad_tile_ids.npy`, `quad_quantized.npy`, `quad_catalog_coords.npy`, and a `buckets/` directory. That format exists in the codebase, but user-facing documentation for the GUI can stay focused on the **Build index** button, which currently goes through the converted ASTAP index workflow.  

### 6. Practical advice

For small fields of view, ZeSolver itself suggests going with deeper **Gaia DR3** databases. 

Always keep:
the **Database** folder for the downloaded source files
the **Index root** folder for the generated index

Do not mix the two. Keeping them separate avoids rebuild issues and allows ZeSolver to properly detect newly added catalog families for indexing.  

### 7. Quick summary

1. Choose a **Database folder**.
2. Download the files from the **Database** tab or from the provided source pages.
3. Verify hashes if you have the expected SHA256 values.
4. Define a separate **Index root**.
5. Open **Settings** and click **Build index**.
6. Wait for the manifest, tiles, and hash tables to be created.  
