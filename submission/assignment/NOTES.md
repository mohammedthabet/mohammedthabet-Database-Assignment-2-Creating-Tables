# BidNile — Assignment Notes

## 1. Schemas, tables, and rationale
The initial design is split into four business schemas. `Marketing` is added later in Task 3.12, as required.
- **Core:** `Country`, `City`, `Member`, `Wallet` — geographic reference data and member accounts.
- **Catalogue:** `Category`, `Item`, `ItemPhoto` — product classification, listed goods, and photos.
- **Operations:** `Warehouse`, `Employee` — storage and staff operations.
- **Auctions:** `Auction`, `Bid` — auction lifecycle and bidding.
- **Marketing (added in 3.12):** `AuctionFollow` — engagement/follow data.
Final state: 5 schemas and 12 tables.

## 2. Relationship types and mapping
- **1:1:** `Core.Member` to `Core.Wallet`. `Wallet.MemberId` is unique and references `Member.MemberId`, so each member can have at most one wallet. The supplied final schema also has a separate `WalletId` primary key.
- **1:N:** Country→City; City→Member/Warehouse; Category→Item; Member→Item as seller; Warehouse→Employee; Item→Auction.
- **M:N:** Member↔Auction through `Auctions.Bid`, and through `Marketing.AuctionFollow`.
- **Recursive:** `Core.Member.InvitedByMemberId` references `Core.Member.MemberId`; `Catalogue.Category.ParentCategoryId` references `Catalogue.Category.CategoryId`.
- **Circular:** `Operations.Employee.WarehouseId` references Warehouse, while `Operations.Warehouse.ManagerMemberId` references Employee.
- **Weak entity:** `Catalogue.ItemPhoto`; composite PK (`ItemId`, `PhotoPosition`), dependent on Item, with `ON DELETE CASCADE`.

## 3. Data type decisions
- **GUID for members:** member IDs may be generated on a mobile device before reaching the server.
- **BIGINT for bids:** the assignment anticipates more than 2.1 billion bids.
- **FLOAT for GPS:** coordinates are approximate measurements with many decimal places. **DECIMAL for money** provides exact fixed precision and scale.
- **DATETIMEOFFSET for auctions:** preserves the local time-zone offset for Cairo, Riyadh, and Dubai.

## 4. Why the circular relationship is not created entirely inside CREATE TABLE
The two tables depend on one another. Create both tables first, then add the circular foreign keys with `ALTER TABLE` after both referenced tables exist.

## 5. Data insertion order
Data was imported using the SSMS Import/Export Wizard. Logical dependency order:
1. `Core.Country`
2. `Core.City`
3. `Core.Member`
4. `Operations.Warehouse` and `Operations.Employee`
5. `Core.Wallet`
6. `Catalogue.Category`
7. `Catalogue.Item`
8. `Catalogue.ItemPhoto`
9. `Auctions.Auction`
10. `Auctions.Bid`
11. `Marketing.AuctionFollow`
Do not add hand-written INSERT statements to Task 4.

## 6. Errors in 3.6 and 3.11
- **Task 3.6:** `SQLQuery20.sql` checks for values above the `SMALLINT` maximum (32,767), then removes `CK_Warehouse_MaxItems`, changes `MaxItems` from `INT` to `SMALLINT`, and recreates the named `CHECK (MaxItems > 0)`. The failure condition was a value outside the `SMALLINT` range; the script explicitly checks for it before altering the column.
- **Task 3.11:** `SQLQuery27.sql` identifies the default constraint attached to `IsVerified`; `SQLQuery28.sql` drops `DF_Member_IsVerified` first, then drops `IsVerified`. `VerifiedAt` is added as nullable in `SQLQuery26.sql`.

## 7. LeetCode 238 hand trace — [1, 2, 3, 4]
| Index | Value | Prefix (left product) | Suffix (right product) | Output |
|---:|---:|---:|---:|---:|
| 0 | 1 | 1 | 24 | 24 |
| 1 | 2 | 1 | 12 | 12 |
| 2 | 3 | 2 | 4 | 8 |
| 3 | 4 | 6 | 1 | 6 |
Result: `[24, 12, 8, 6]`.

## Task 3 evidence and limitations
- The uploaded SQLQuery files document table creation and most ALTER work. `SQLQuery13.sql` and `SQLQuery3.sql` were not among the uploaded files; the final `BidNile.sql` nevertheless contains all 12 final tables, including `Marketing.AuctionFollow`.
- **Task 3.4 is not documented by a separate uploaded query.** The final schema contains the final names `Auctions.Bid.DeviceIp` and `Operations.Warehouse.MaxItems`, but the historical `sp_rename` statements are not present in the uploaded query set.
- The handoff reports successful validation on `BidNile_Test`: 12 tables, 105 rows, 19/19 trusted FKs, 22/22 valid CHECK constraints, and zero tables in `dbo`. These are prior reported results, not a new execution performed during packaging.
- Add genuine screenshots for the three required constraint errors and LeetCode Accepted to `docs/screenshots/`. No evidence screenshots have been fabricated.
