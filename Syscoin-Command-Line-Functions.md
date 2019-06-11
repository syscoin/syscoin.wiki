## Table of Contents
[Control](#control)  
[Blockchain](#blockchain)  
[Control](#control-1)  
[Generating](#generating)  
[Governance](#governance)  
[Governancewallet](#governancewallet)  
[Mining](#mining)  
[Network](#network)  
[Rawtransactions](#rawtransactions)  
[Syscoin](#syscoin)  
[Syscoinwallet](#syscoinwallet)  
[Utilities](#utilities)  
[Wallet](#wallet)  
[Zmq](#zmq)  


## Blockchain

getbestblockhash  
getblock "blockhash" ( verbosity )  
getblockchaininfo  
getblockcount  
getblockfilter "blockhash" ( "filtertype" )  
getblockhash height  
getblockheader "blockhash" ( verbose )  
getblockstats hash_or_height ( stats )  
getchaintips  
getchaintxstats ( nblocks "blockhash" )  
getdifficulty  
getmempoolancestors "txid" ( verbose )  
getmempooldescendants "txid" ( verbose )  
getmempoolentry "txid"   
getmempoolinfo  
getrawmempool ( verbose )  
gettxout "txid" n ( include_mempool )  
gettxoutproof ["txid",...] ( "blockhash" )  
gettxoutsetinfo  
preciousblock "blockhash"  
pruneblockchain height  
savemempool  
scantxoutset "action" [scanobjects,...]  
verifychain ( checklevel nblocks )  
verifytxoutproof "proof"  
  
## Control  

getmemoryinfo ( "mode" )  
getrpcinfo  
help ( "command" )  
logging ( ["include_category",...] ["exclude_category",...] )  
stop  
uptime  
  
## Generating  
  
generate nblocks ( maxtries )  
generatetoaddress nblocks "address" ( maxtries )  
  
## Governance  
  
getgovernanceinfo  
getsuperblockbudget index  
masternodelist ( "mode" "filter" )  
mnsync "command"  
sentinelping version  
spork "command"  
voteraw "masaternode-tx-hash" masternode-tx-index "governancehash" "vote-signal" "vote" time "vote-sig"  
  
## Governancewallet  
  
gobject "command"  
masternode "command"  
masternodebroadcast "command"  
  
## Mining  
  
createauxblock "address"  
getauxblock ( "hash" "auxpow" )  
getblocktemplate "template_request"  
getmininginfo  
getnetworkhashps ( nblocks height )  
prioritisetransaction "txid" ( dummy ) fee_delta  
submitauxblock "hash" "auxpow"  
submitblock "hexdata" ( "dummy" )  
submitheader "hexdata"  
  
## Network  
  
addnode "node" "command"  
clearbanned  
disconnectnode ( "address" nodeid )  
getaddednodeinfo ( "node" )  
getconnectioncount  
getnettotals  
getnetworkinfo  
getnodeaddresses ( count )  
getpeerinfo  
listbanned  
ping  
setban "subnet" "command" ( bantime absolute )  
setnetworkactive state  
  
## Rawtransactions  
  
analyzepsbt "psbt"  
combinepsbt ["psbt",...]  
combinerawtransaction ["hexstring",...]  
converttopsbt "hexstring" ( permitsigdata iswitness )  
createpsbt [{"txid":"hex","vout":n,"sequence":n},...] [{"address":amount},{"data":"hex"},...] ( locktime replaceable )  
createrawtransaction [{"txid":"hex","vout":n,"sequence":n},...] [{"address":amount},{"data":"hex"},...] ( locktime   replaceable )
decodepsbt "psbt"  
decoderawtransaction "hexstring" ( iswitness )  
decodescript "hexstring"  
finalizepsbt "psbt" ( extract )  
fundrawtransaction "hexstring" ( options iswitness )  
getrawtransaction "txid" ( verbose "blockhash" )  
joinpsbts ["psbt",...]  
sendrawtransaction "hexstring" ( maxfeerate )  
signrawtransactionwithkey "hexstring" ["privatekey",...] (   [{"txid":"hex","vout":n,"scriptPubKey":"hex","redeemScript":"hex","witnessScript":"hex","amount":amount},...] "sighashtype" )  
testmempoolaccept ["rawtx",...] ( maxfeerate )  
utxoupdatepsbt "psbt"  
  
## Syscoin  
  
addressbalance "address"  
assetallocationbalance asset_guid "address"  
assetallocationinfo asset_guid "address"  
assetallocationsenderstatus `<asset_guid> <address> <txid>`  
assetinfo asset_guid   
convertaddress "address"  
getblockhashbytxid "txid"  
listassetallocationmempoolbalances ( count from {"addresses_array":["sender_address",...]} )  
listassetallocations ( count from {"asset_guid":n,"addresses":["address",...]} )  
listassetindex ( page ) [asset_guid,"address",...]  
listassetindexallocations address  
listassetindexassets address  
listassets ( count from {"txid":"str","asset_guid":n,"addresses":["address",...]} )  
syscoindecoderawtransaction "hexstring"  
syscoingetspvproof "txid" ( "blockhash" )  
syscoingettxroot height  
syscoinsetethheaders [blocknumber, blockhash, previoushash, txroot, txreceiptroot] ...  
syscoinsetethstatus "syncing_status" highest_block  
syscoinstartgeth  
syscoinstopgeth  
tpstestadd [starttime] [{"tx":"hex"},...]  
tpstestinfo  
tpstestsetenabled [enabled]  
  
## Syscoinwallet   
  
assetallocationburn asset_guid "address" amount "ethereum_destination_address"  
assetallocationlock asset_guid "addressfrom" "txid" output_index ( "witness" )  
assetallocationmint asset_guid "address" amount blocknumber "tx_hex" "txroot_hex" "txmerkleproof_hex" "merklerootpath_hex"  "receipt_hex" "receiptroot_hex" "receiptmerkleproof_hex" ( "witness" )  
assetallocationsend asset_guid "address_sender" "address_receiver" amount  
assetallocationsendmany asset_guid "addressfrom" [assetallocationsend object]... ( "witness" )  
assetnew "address" "symbol" "public_value" "contract" precision total_supply max_supply update_flags "witness"  
assetsend asset_guid "address" amount  
assetsendmany asset_guid [assetsendobjects,...] ( "witness" )  
assettransfer asset_guid "address" "witness"  
assetupdate asset_guid "public_value" "contract" supply update_flags "witness"  
syscoinburn "funding_address" amount "ethereum_destination_address"  
syscoinmint "address" amount blocknumber "tx_hex" "txroot_hex" "txmerkleproof_hex" "merklerootpath_hex" "receipt_hex"   "receiptroot_hex" "receiptmerkleproof_hex" ( "witness" )  
syscointxfund "hexstring" "address" ( output_index )  
  
## Utilities  
  
createmultisig nrequired ["key",...] ( "address_type" )  
deriveaddresses "descriptor" ( range )  
estimatesmartfee conf_target ( "estimate_mode" )  
getdescriptorinfo "descriptor"  
signmessagewithprivkey "privkey" "message"  
validateaddress "address"  
verifymessage "address" "signature" "message"  
  
## Wallet  
  
abandontransaction "txid"  
abortrescan  
addmultisigaddress nrequired ["key",...] ( "label" "address_type" )    
backupwallet "destination"  
bumpfee "txid" ( options )  
createwallet "wallet_name" ( disable_private_keys blank "passphrase" )  
dumpprivkey "address"  
dumpwallet "filename"  
encryptwallet "passphrase"  
getaddressesbylabel "label"  
getaddressinfo "address"  
getbalance ( "dummy" minconf include_watchonly )  
getbalances  
getnewaddress ( "label" "address_type" )  
getrawchangeaddress ( "address_type" )  
getreceivedbyaddress "address" ( minconf )  
getreceivedbylabel "label" ( minconf )  
gettransaction "txid" ( include_watchonly )  
getunconfirmedbalance  
getwalletinfo  
importaddress "address" ( "label" rescan p2sh )  
importmulti "requests" ( "options" )  
importprivkey "privkey" ( "label" rescan )  
importprunedfunds "rawtransaction" "txoutproof"  
importpubkey "pubkey" ( "label" rescan )  
importwallet "filename"  
keypoolrefill ( newsize )  
listaddressgroupings  
listlabels ( "purpose" )  
listlockunspent  
listreceivedbyaddress ( minconf include_empty include_watchonly "address_filter" )  
listreceivedbylabel ( minconf include_empty include_watchonly )  
listsinceblock ( "blockhash" target_confirmations include_watchonly include_removed )  
listtransactions ( "label" count skip include_watchonly )  
listunspent ( minconf maxconf ["address",...] include_unsafe query_options )  
listwalletdir  
listwallets  
loadwallet "filename"  
lockunspent unlock ( [{"txid":"hex","vout":n},...] )  
removeprunedfunds "txid"  
rescanblockchain ( start_height stop_height )  
sendmany "" {"address":amount} ( minconf "comment" ["address",...] replaceable conf_target "estimate_mode" )  
sendtoaddress "address" amount ( "comment" "comment_to" subtractfeefromamount replaceable conf_target "estimate_mode" )  
sethdseed ( newkeypool "seed" )  
setlabel "address" "label"  
settxfee amount  
signmessage "address" "message"  
signrawtransactionwithwallet "hexstring" (   [{"txid":"hex","vout":n,"scriptPubKey":"hex","redeemScript":"hex","witnessScript":"hex","amount":amount},...] "sighashtype" )  
unloadwallet ( "wallet_name" )  
walletcreatefundedpsbt [{"txid":"hex","vout":n,"sequence":n},...] [{"address":amount},{"data":"hex"},...] ( locktime   options bip32derivs )
walletlock  
walletpassphrase "passphrase" timeout  
walletpassphrasechange "oldpassphrase" "newpassphrase"  
walletprocesspsbt "psbt" ( sign "sighashtype" bip32derivs )  
  
## Zmq  
  
getzmqnotifications  