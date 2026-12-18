# Payloads — crypto

_Verbatim payload / request patterns extracted from findings in this repo. Nothing invented._

## 1. x402 integration security
- Source: `telegram writeups (verbatim excerpts)`

```
// Use OpenZeppelin's ECDSA library which includes EIP-2 checks
import "@openzeppelin/contracts/utils/cryptography/ECDSA.sol";
function verifyPayment(bytes32 hash, bytes memory signature) internal {
  address signer = ECDSA.recover(hash, signature);
  require(signer == expectedPayer, "Invalid signature");
  // ECDSA.recover automatically enforces s-value restrictions
}
```

## 2. 🛡️ Replay Attacks in Blockchain: What You Need to Know
- Source: `telegram writeups (verbatim excerpts)`

```
function addKYCAddressViaSignature( ... ) external {
    require(v == 27 || v == 28, "KYCRegistry: invalid v value in signature");
    require(
      !kycState[kycRequirementGroup][user],
      "KYCRegistry: user already verified"
    );
    require(block.timestamp <= deadline, "KYCRegistry: signature expired");
    bytes32 structHash = keccak256(
      abi.encode(_APPROVAL_TYPEHASH, kycRequirementGroup, user, deadline)
    ); // @audit - nonce needs to be encoded here to prevent replay
    bytes32 expectedMessage = _hashTypedDataV4(structHash);
    address signer = ECDSA.recover(expectedMessage, v, r, s);
    _checkRole(kycGroupRoles[kycRequirementGroup], signer);
    kycState[kycRequirementGroup][user] = true;
    // ...
}
```

## 3. 🛡️ Replay Attacks in Blockchain: What You Need to Know
- Source: `telegram writeups (verbatim excerpts)`

```
struct ReplayResistantMessage {
	uint256 number;
	uint256 deadline;
	uint256 nonce;
}
bytes32 public constant REPLAY_RESISTANT_MESSAGE_TYPEHASH =
	keccak256("Message(uint256 number,uint256 deadline,uint256 nonce)");
// Keep track of nonces!
mapping(address => mapping(uint256 => bool)) public noncesUsed;
mapping(address => uint256) public latestNonce;
// Include a deadline and a nonce in the signature
function getSignerReplayResistant(
	uint256 message,
	uint256 deadline,
	uint256 nonce,
	uint8 _v,
	bytes32 _r,
	bytes32 _s
)
	public
	view
	returns (address)
{
	// Arguments when calculating hash to validate
	// 1: byte(0x19) - the initial 0x19 byte
	// 2: byte(1) - the version byte
	// 3: hashstruct of domain separator (includes the typehash of the domain struct)
	// 4: hashstruct of message (includes the typehash of the message struct)
	bytes1 prefix = bytes1(0x19);
	bytes1 eip712Version = bytes1(0x01); // EIP-712 is version 1 of EIP-191
	bytes32 hashStructOfDomainSeparator = i_domain_separator;
	bytes32 hashedMessage = keccak256(
		abi.encode(
			REPLAY_RESISTANT_MESSAGE_TYPEHASH,
			ReplayResistantMessage({ number: message, deadline: deadline, nonce: nonce })
		)
	);
	bytes32 digest = keccak256(abi.encodePacked(prefix, eip712Version, hashStructOfDomainSeparator, hashedMessage));
	return ecrecover(digest, _v, _r, _s);
}
// This doesn't have all data fields suggested above, like contract claimants, signature length, etc
function verifySignerReplayResistant(
	ReplayResistantMessage memory message,
	uint8 _v,
	bytes32 _r,
	bytes32 _s,
	address signer
)
	public
	returns (bool)
{
	// 1. Use unused unique nonce
	require(!noncesUsed[signer][message.nonce], "Need unique nonce");
	noncesUsed[signer][message.nonce] = true;
	latestNonce[signer] = message.nonce;
	// 2. Expiration Date
	require(block.timestamp < message.deadline, "Expired");
	// Check ecrecover's return result
	address actualSigner = getSignerReplayResistant(message.number, message.deadline, message.nonce, _v, _r, _s);
	require(actualSigner != address(0));
	require(signer == actualSigner);
	// 3. Restrict the s value to a single half
	// This prevents "signature malleability"
	// https://github.com/OpenZeppelin/openzeppelin-contracts/blob/b5a7f977d8a57b6854545522e36d91a0c11723cd/contracts/utils/cryptography/ECDSA.sol#L128
	if (uint256(_s) > 0x7FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF5D576E7357A4501DDFE92F46681B20A0) {
		revert("bad s");
}
	// 4. Use chainId
	// In the domain separator
	// 5. Other data
	// None
	return true;
}
```

## 4. Extplorer | Proving Grounds | OSCP Preparation
- Source: `telegram writeups (verbatim excerpts)`

```
$ pwd
/var/www/html/filemanager/config
$ ls -la
total 36
drwxr-xr-x  2 www-data www-data 4096 Apr  6  2023 .
drwxr-xr-x 11 www-data www-data 4096 May 25 15:50 ..
-rw-r--r--  1 www-data www-data   15 Feb 23  2016 .htaccess
-rw-r--r--  1 www-data www-data  413 Apr  6  2023 .htusers.php
-rw-rw-r--  1 www-data www-data   99 Apr  6  2023 bookmarks_extplorer_admin.php
-rw-r--r--  1 www-data www-data 3007 Jan  6  2022 conf.php
-rw-r--r--  1 www-data www-data   44 Feb 23  2016 index.html
-rw-r--r--  1 www-data www-data 7871 Jan  6  2022 mimes.php
$ cat .htusers.php
<?php 
 // ensure this file is being included by a parent file
 if( !defined( '_JEXEC' ) && !defined( '_VALID_MOS' ) ) die( 'Restricted access' );
 $GLOBALS["users"]=array(
 array('admin','21232f297a57a5a743894a0e4a801fc3','/var/www/html','http://localhost','1','','7',1),
 array('dora','$2a$08$zyiNvVoP/UuSMgO2rKDtLuox.vYj.3hZPVYq3i4oG3/CtgET7CjjS','/var/www/html','http://localhost','1','','0',1),
);
```

## 5. FunboxEasyEnum | Proving Grounds | OSCP Preparation
- Source: `telegram writeups (verbatim excerpts)`

```
$ cat config-db.php
<?php
##
## database access settings in php format
## automatically generated from /etc/dbconfig-common/phpmyadmin.conf
## by /usr/sbin/dbconfig-generate-include
##
## by default this file is managed via ucf, so you shouldn't have to
## worry about manual changes being silently discarded.  *however*,
## you'll probably also want to edit the configuration file mentioned
## above too.
##
$dbuser='phpmyadmin';
$dbpass='tgbzhnujm!';
$basepath='';
$dbname='phpmyadmin';
$dbserver='localhost';
$dbport='3306';
$dbtype='mysql';
```
