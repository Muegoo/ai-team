> Legacy: บันทึกประวัติของ Orca เท่านั้น ไม่ใช่กติกาปัจจุบัน (ดู [ADR 0002](docs/adr/0002-t3-code-orchestrator.md))

# บันทึกความสามารถ Orca

## สถานะ macOS ปัจจุบัน

ตรวจพบ Orca 1.4.221 บน macOS และ `orca status --json` รายงานว่า runtime ready/reachable เมื่อรันนอก sandbox; คำสั่งใน sandbox ถูกปฏิเสธด้วย `runtime_access_denied` การตรวจสถานะเบื้องต้นนี้เพียงอย่างเดียวไม่ได้ dispatch worker หรือทดสอบ lifecycle และไม่ได้ยืนยัน authentication ของบัญชี, model entitlement หรือ account routing รายละเอียด launch จริงล่าสุดบันทึกแยกไว้ด้านล่าง

### หลักฐานการ launch ล่าสุด — 19 ตุลาคม 2026

Launch receipt ระบุว่า Codex Luna ที่ effort `high` เป็น effective launch และ launch สำเร็จ หลังจากนั้นตรวจ links แบบ read-only ได้ แต่ติด usage limit ก่อนส่ง `worker_done`; task จึงล้มเหลว และ worker ถูกหยุดและ release แล้ว การตรวจนี้ไม่ยืนยัน lifecycle success หรือ benchmark result และไม่ได้ยืนยัน account routing นอกเหนือจากข้อมูลใน receipt

## บันทึกจากเครื่อง Windows ในงานวิจัยเดิม

ข้อมูลต่อไปนี้เป็น historical observation จากเครื่อง Windows ไม่ใช่หลักฐานความเข้ากันได้หรือพฤติกรรมบน macOS ปัจจุบัน

ตรวจวันที่ 18 ตุลาคม 2026 ด้วยคำสั่งอ่านคู่มือและ help เท่านั้น ไม่ได้ launch worker, สลับบัญชี หรือแก้ settings

พบ executable `orca` บนเครื่อง Windows ที่ใช้ค้นคว้า โดยละ path ของเครื่องไว้เพราะเป็นข้อมูลเฉพาะเครื่อง

## หลักฐาน

- `orca skills get orchestration`: คู่มือ runtime แยก Run / Task / Dispatch, ระบุ task contract และวงจร inbox → settle → reuse/retain/release
- `orca skills get orchestration --reference references/coordinator-loop.md`: เริ่ม ready wave ก่อน wait; ใช้ `--model` / `--effort` เมื่อรองรับ; ตรวจ `launch.requested` เทียบ `launch.effective`
- `orca orchestration worker-start --help`: รองรับ `--agent`, `--model`, `--effort`, `--task` หรือ `--spec`, `--deps`, `--worktree`, `--terminal`, `--run`; `--effort` ต้องมี `--model`; ไม่ใช้ model override กับการ reuse `--terminal`
- `orca agent launch --help`: เลือก agent/provider, model และ effort ได้ใน workspace เดิม
- `orca account list --help`: build นี้อธิบาย filter สำหรับ `opencode|devin`; ไม่ใช้เป็นหลักฐานว่าระบุบัญชี Codex/Claude ต่อ worker ได้
- `orca --help`: มี `account add` สำหรับ Claude/Codex ใน common commands แต่ไม่มี account selector ใน synopsis ของ `worker-start`/`agent launch` ที่ตรวจ จึงยังต้องยืนยันเส้นทางเลือกบัญชีจริงจาก build/UI/schema ที่เกี่ยวข้องก่อนลงมือ
- `orca skills get orca-cli`: คู่มือการใช้ worktree/terminal; folder workspace ใช้ได้; browser ภายใน Orca ต้องใช้คู่มือ browser ของ Orca

คำสั่ง help/guide คืน exit code 0 พร้อม stderr จาก Crashpad ว่า `CreateFile: Access is denied. (0x5)` การอ่านคู่มือยังสำเร็จ แต่ยังไม่ได้ทดสอบ runtime launch หรือระบบ account routing จึงไม่อ้างว่าทำงานครบ end-to-end

## ตัวอย่างคำสั่งสำหรับขั้นนำไปใช้งาน

เป็นตัวอย่างสำหรับ coordinator ที่อ่านคู่มือปัจจุบันแล้ว ไม่ใช่สคริปต์ติดตั้งหรือขั้นตอนครบวงจร และยังไม่ได้รันคำสั่งด้านล่าง

```powershell
orca status --json
orca orchestration run-create --objective "งานที่มีขอบเขตและเกณฑ์สำเร็จชัดเจน" --json
orca orchestration worker-start --spec "Scout-A: อ่านเฉพาะโมดูล A และส่งหลักฐานตาม contract" --worktree current --agent codex --model gpt-6-luna --effort low --json
orca orchestration worker-start --spec "Scout-B: อ่านเฉพาะโมดูล B และส่งหลักฐานตาม contract" --worktree current --agent codex --model gpt-6-luna --effort low --json
```

เลือกโมเดลตามสิทธิ์บัญชีจริง ตรวจ launch receipt และทำวงจร wait/รับผล/cleanup ให้ครบตามคู่มือ อย่าใช้สองคำสั่งนี้เป็นหลักฐานว่า worker ใช้คนละบัญชี และอย่าใช้ `current` สำหรับ worker ที่แก้ไฟล์ชุดเดียวกันโดยไม่มี ownership

การนำแบบนี้ไปบังคับใช้จริงยังต้องตรวจ account identity, model availability, sandbox/tool permissions และทดสอบงานขนาดเล็กหนึ่งรอบ ไม่จำเป็นต้องซื้อ API เพื่อเริ่มทดลองแบบหนึ่งบัญชี
