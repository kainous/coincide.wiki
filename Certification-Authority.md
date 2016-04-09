# Principal Certification Authority
The block-chain is used to register authority. The first registrar is a principal authority, and can designate additional principal authorities. The purpose of the principal authority is to do background checks on other authorities in order to ensure that they are who they say they are when they register. The principal authorities register additional authorities on the block-chain.

# Certificate Revocation
A certificate of a principal certification authority must expire, and can also be revoked. Revocation occurs on the block-chain as well. If there are fewer than 5 active principal certification authorities, any revocation issued by any principal certification authority causes all transactions signed after the revocation date to be voided. If there are more than 5 active principal certification authorities, when 1/5 of the principal certification authorities have revoked a certificate, all transactions after the most recent revocation date are to be voided.

# Subordinate Certificate Authority
A principal authority cannot do a background check on every request. Therefore, SCAs are designated to do their own background checks. 

Examples of these are:
* Schools registering their students
* Corporations registering their employees
* Government agencies that register citizen IDs

# Certificates
TBD - Information in this section will include certificates that are necessary for the operation of the system. Those certificates necessary for operation of coincide are not the only kinds supported, as any certificate could end up on the block-chain. Try to use already defined standards wherever possible.

# Private Information in Certificates
Certificates on the block-chain must not permit private information. It is the responsibility of a certificate authority to ensure that they are not placing private information on the block-chain. If a private key is ever taken, the block-chain is essentially eternal, and that private information will become public after that time. If a certificate authority is found to be placing private information on the block-chain, a revocation will be made to the authority.

Examples of private information would include:
* Name of an individual or individuals
* Address of individual or individuals
* Private key

Examples of public information would include:
* Name of a company or corporation
* Address of a company or a corporation
* Public key