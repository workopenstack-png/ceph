# Standard Operating Procedure (SOP)
## Raw Disk Verification Before Adding Ceph OSDs

**Environment:** Ceph / Cephadm-managed clusters  
**Scope:** All Ceph storage nodes  
**Purpose:** Verify newly added raw disks before deploying them as Ceph OSDs.

---

### 1. Objective

Before adding a new disk as a Ceph OSD, it is important to verify that the disk is not already in use and does not contain recognizable remnants of previous filesystem, partition, LVM, or Ceph configurations.

This SOP describes a sequence of read-only checks to assess disk eligibility without modifying existing data.

### 2. Identify Available Disks

Start by identifying all block devices on the storage node.

**Command:**
```bash
lsblk
```

**What to verify:**
- Disk names and capacities.
- Existing partitions.
- LVM devices.
- Mounted filesystems.
- Existing Ceph OSD devices.

Identify the newly added disks and distinguish them from:
- Operating system disks.
- Existing Ceph OSD disks.
- Other disks currently in use.

**Important:** Do not assume that `/dev/sdX` names remain consistent across reboots. Verify disk identity using WWN and serial numbers.

### 3. Check Filesystem and Partition Signatures

Use `wipefs -n` to inspect recognizable signatures without removing them.

**Command:**
```bash
for d in sdX sdY sdZ; do
    echo "========== /dev/$d =========="
    wipefs -n /dev/$d
done
```

Replace the example disk names with the actual candidate devices.

**Expected result:**

No signatures should be reported.

**Purpose:**
- Identifies recognizable filesystem signatures.
- Identifies partition-table signatures.
- Helps identify previous disk usage.

The `-n` option performs a read-only inspection.

### 4. Check Existing LVM Metadata

Ceph commonly uses LVM to manage OSD block devices.

**Command:**
```bash
pvs -o pv_name,vg_name,pv_uuid
```

**What to verify:**
- Identify existing physical volumes.
- Check their associated volume groups.
- Confirm that candidate disks are not registered as existing LVM physical volumes.

**Expected result:**

Candidate disks should not appear in the LVM physical volume list.

### 5. Check Filesystem and Mount Information

**Command:**
```bash
lsblk -f
```

**What to verify:**
- FSTYPE
- FSVER
- LABEL
- UUID
- MOUNTPOINTS

**Expected result:**

Candidate disks should not have recognizable filesystems, filesystem UUIDs, or mount points.

### 6. Check Partition Tables

Use `parted` to inspect the partition table of each candidate disk.

**Command:**
```bash
for d in sdX sdY sdZ; do
    echo "========== /dev/$d =========="
    parted -s /dev/$d print
done
```

**Expected result for an unpartitioned raw disk:**
```text
Error: /dev/sdX: unrecognised disk label
Partition Table: unknown
```

**Interpretation:**

This indicates that no recognized partition table was detected.

An unpartitioned disk is acceptable for raw Ceph OSD deployment.

### 7. Check Block Device Signatures

Use `blkid` in low-level probing mode.

**Command:**
```bash
for d in sdX sdY sdZ; do
    echo "========== /dev/$d =========="
    blkid -p /dev/$d
    echo "Exit code: $?"
done
```

**Expected result:**

No recognizable signatures should be reported.

An exit code of 2 generally indicates that no recognizable signature was found.

### 8. Verify Existing Ceph BlueStore Metadata

Ceph provides `ceph-bluestore-tool` to inspect BlueStore metadata.

**Check whether the utility is available:**
```bash
which ceph-bluestore-tool
```

If the Ceph environment is containerized, check inside an existing Ceph container:

```bash
docker exec <OSD_CONTAINER_NAME> \
which ceph-bluestore-tool
```

If available, inspect the candidate device:

```bash
ceph-bluestore-tool show-label --dev /dev/sdX
```

For a containerized environment:

```bash
docker exec <OSD_CONTAINER_NAME> \
ceph-bluestore-tool show-label --dev /dev/sdX
```

**Important:**

The container must have access to the candidate device. If the device node is unavailable inside the container, the command will fail with a device-not-found error.

Such an error is inconclusive. It does not indicate that the disk is clean.

Do not modify container device mappings just to perform this preliminary check.

### 9. Final Verification Checklist

Before proceeding with OSD deployment, evaluate the following:

| Verification | Expected Result |
|---|---|
| Disk identification | Correct disk and capacity |
| Disk WWN/serial | Matches intended physical disk |
| `wipefs -n` | No recognizable signatures |
| `pvs` | No candidate disk registered as an LVM PV |
| `lsblk -f` | No filesystem or mount point |
| `parted` | No existing partition table, if an unpartitioned disk is intended |
| `blkid -p` | No recognizable signatures |
| BlueStore metadata | No old label detected, or verification completed through another reliable method |

### 10. Important Safety Considerations

1. Always verify the physical disk identity before performing any operation.
2. Never assume Linux device names remain unchanged.
3. Do not execute destructive commands during the initial verification stage.
4. Do not use `wipefs`, `sgdisk --zap-all`, `pvremove`, or `ceph-volume lvm zap` without confirming disk ownership and obtaining the necessary approval.
5. Absence of filesystem signatures does not guarantee that the disk contains no previous data.
6. If previous Ceph metadata is suspected, investigate it before reusing the disk.
7. Ensure the disk is not mounted, allocated to another application, or already associated with an OSD.

### 11. Conclusion

After completing the verification process, candidate disks can be classified as:

- **Verified clean:** All relevant checks completed successfully, with no conflicting metadata detected.
- **Provisionally clean:** Filesystem, partition and LVM checks passed, but some metadata checks remain incomplete.
- **Not suitable for deployment:** Existing filesystem, LVM, Ceph metadata, mounts, or other conflicting usage detected.

Only after confirming disk ownership, data preservation requirements, and metadata status should the disks proceed to Ceph OSD preparation through Ceph Orchestrator.

---

**Document:** Raw Disk Verification Before Adding Ceph OSDs  
**Type:** Operational SOP  
**Applicability:** Generic – all Ceph storage nodes  
**Execution approach:** Read-only verification before disk preparation.
