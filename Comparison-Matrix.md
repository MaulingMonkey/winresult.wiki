|  ?  |  SC |  EC | SH  | EH  | OK  | Err | HR  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| SC  | ✔️ | 🐞 |  ⚠️ |  !  | ⚠️ |  !  | ⚠️ |
| EC  | 🐞 | ✔️ |  🐞 |  !  |
| SH  | ⚠️ | 🐞 |  ✔️ |  !  |
| EH  |  ! |  !  |  !  | ✔️  |
| OK  |
| Err |
| HR  |

| Key | Range                             | Description |
| --- | ---------------------------------:|:----------- |
| SC  |          `0x0000 ..=      0xFFFF` | S_OK, S_FALSE, ERROR_SUCCEED, and other
| EC  |          `0x0000 ..=      0xFFFF` | ERROR_* and other failure codes
| SH  |     `0x0000_0000 ..= 0x7FFF_FFFF` | Successful HRESULTs
| EH  |     `0x8000_0000 ..= 0xFFFF_FFFF` | Error HRESULTs
| OK  |        `0x0_0000 ..= 0x7FFF_FFFF` | Successes (codes or hresults)
| Err | not    `0x1_0000 ..= 0x7FFF_FFFF` | Errors    (codes or hresults)
| HR  |                              all  | HRESULTs

| Key | Description |
| --- | ----------- |
| ✔️ | Good comparison
| 🐞 | Certain bug
| ⚠️ | Possible bug (win32 non-hresult success vs win32 facility hresult success)
|  !  | Never true
